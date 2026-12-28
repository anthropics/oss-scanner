# Threat model

## What this project does and where untrusted input enters
OpenZFS is a combined volume manager and file system. One codebase ships as kernel
modules for Linux (`module/os/linux`) and FreeBSD (`module/os/freebsd`), with shared
platform-independent code in `module/zfs`, `module/zcommon`, `module/nvpair`,
`module/icp`, `module/lua`, `module/zstd`, etc., plus userland tools and libraries
(`cmd/`, `lib/`). Both platforms are in scope; findings in shared code affect both.

Untrusted input enters through:
- **The ZFS ioctl interface** (`/dev/zfs`, `zfs_ioctl.c` and the per-OS ioctl glue).
  Some ioctls are reachable by unprivileged users, and many more by users granted
  delegated permissions with `zfs allow`. nvlist decoding of ioctl arguments
  (`module/nvpair`) and channel programs (`zfs program`, `module/lua`) belong here.
- **Delegated administration**: users granted permissions with `zfs allow`, datasets
  delegated to a FreeBSD jail (`zfs jail`, `jailed=on`), and datasets attached to a
  Linux user namespace (`zfs zone`, `zoned=on`) are untrusted. Anything they can pass
  in is attacker input: property values (including user properties), dataset and
  snapshot names, `zfs create`/`clone`/`rename`/`promote`/`rollback`/`destroy`,
  `snapshot`/`hold`/`bookmark`, `send` and `receive` (their streams are untrusted),
  `mount`/`share`, `load-key`/`change-key`, `userquota`/`groupquota`/`projectquota`,
  `diff`, and further `zfs allow` grants. Escaping the delegated subtree or the
  granted permission set is in scope.
- **File system operations by local users** on mounted datasets: VFS/vnode ops,
  ZPL (`zfs_vnops*`, `zfs_znode*`, `zfs_dir*`), xattrs, ACLs (POSIX ACLs on Linux,
  NFSv4 ACLs on FreeBSD), snapshots in `.zfs/`, zvols, and `zfs_ioc` paths reached
  from user namespaces / jails.
- **Send streams** received with `zfs receive` (`dmu_recv.c`, `libzfs_sendrecv.c`).
  Streams often come from another host and should be treated as untrusted, including
  raw (encrypted) sends.
- **On-disk pool data**: importing a pool from untrusted media (labels, uberblocks,
  MOS, block pointers, compressed/embedded blocks, dnodes, ZAP, SA, DDT, spacemaps,
  vdev metadata). Checksums do not protect against an attacker who crafts the image.
- **Native encryption** (`module/icp`, `zio_crypt.c`, `dsl_crypt.c`): key wrapping,
  MAC/IV handling, and anything that leaks plaintext or allows undetected tampering.
- **Userland**: `libzfs`, `libzfs_core`, `libnvpair`, `zed` and its event handling,
  `mount.zfs`, `pam_zfs_key` (`contrib/pam`), `zfs`/`zpool` argument parsing when
  run via delegation or sudo-style wrappers.

## Components that matter most / least
- Most: kernel code reachable by unprivileged or delegated users; `zfs receive`;
  on-disk format parsing on import; native encryption; delegated-permission checks
  (`zfs_deleg.c`, `dsl_deleg.c`, `zfs_secpolicy_*`).
- Less: tools that only root runs against trusted pools (`zdb`, `zhack`, `ztest`).
- Out of scope: `tests/` (ZTS and unit tests), `scripts/`, `contrib/` other than
  `contrib/pam`, and the vendored upstream sources in `module/zstd/lib` and
  `module/lua` except where OpenZFS-specific glue introduces the bug.

## How to exercise it
- The image builds the userland (with `--enable-debug`) and the Linux modules.
  `libzpool` runs the same kernel DMU/SPA code in userspace: `ztest`, `zdb`, and
  `zhack` are the easiest way to reproduce on-disk and DMU bugs without loading a
  kernel module. File-backed vdevs (`zpool create p /tmp/f`) work with `zdb -e`.
- `zstream` can dump and manipulate send streams.
- `tests/unit` holds unit tests (`make unit`); `tests/zfs-tests` holds the ZFS Test
  Suite, which needs a loaded module and root.
- The FreeBSD code is not compiled in this image; review it from source.

## How you rate severity
- **Critical**: memory corruption or privilege escalation in the kernel reachable by
  an unprivileged local user, or from a container/jail; bypass of native encryption
  confidentiality or integrity.
- **High**: memory corruption from a crafted send stream on `zfs receive` or from a
  crafted pool on import; delegated-permission (`zfs allow`) bypass, or a delegated, jailed or zoned user
  acting outside their dataset subtree or granted permissions; memory corruption
  reachable through any delegated operation; reading or
  writing data across dataset, snapshot, or permission boundaries; kernel info leaks
  to unprivileged users.
- **Medium**: kernel panic or hang triggerable by an unprivileged user; denial of
  service from a crafted send stream or pool; bugs in `pam_zfs_key` or `zed`.
- **Low**: crashes that need root with trusted input, issues in `zdb`/`zhack`/
  `ztest`, and `ASSERT`/`VERIFY` failures that exist only in `--enable-debug`
  builds (state whether the non-debug build is also affected).
- Data corruption bugs are reliability issues and are rated by who can trigger them.

## Anything to leave alone
- Root running `zpool`/`zfs` against their own trusted pools is trusted; "root can
  destroy the pool" is not a finding.
- Theoretical issues without a reachable path from one of the inputs above.
