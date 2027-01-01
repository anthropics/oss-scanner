# Threat model

## What this project does and where untrusted input enters

- an IKEv2 daemon (iked) that negotiates IPsec SAs and installs them
  in the kernel.

- untrusted traffic enters over the network on UDP ports 500 and 4500
  (NAT-T), before and after peer authentication.

## Components that matter most / least

- iked runs as root and is split into privilege-separated processes:
  the root parent, plus the unprivileged, chrooted ikev2 (network
  input), ca (certificates and private keys) and control processes.

- ikectl and the iked.conf parser are trusted administrator input and
  matter less.

## How to exercise it

- build/ contains a debug build, build-asan/ the same with ASan and
  UBSan.

- build/regress/parser/test_parser feeds crafted IKEv2 messages through
  the payload parser and needs no kernel IPsec support.

- build/regress/dh/dhtest tests the DH and KEM groups.

- iked from build/ is installed with _iked user, /etc/iked and a key
  pair; "iked -dv" runs it in the foreground.

## How you rate severity

- any buffer overflow, use-after-free, or double free is high at
  a minimum.

- If the overflow is controlled and may lead to RCE then it should
  be critical.

- Any authentication bypass in iked should be critical.

- All DoS is medium.

## Anything to leave alone

- nothing currently.
