# Threat model

## What this project does and where untrusted input enters

Jupyter Server is the Python backend of JupyterLab, Jupyter Notebook 7 and the single-user servers of JupyterHub. It serves a REST and WebSocket API to read and write files, start kernels and talk to them, open terminals and convert notebooks with nbconvert.

A user who is logged in can run any code as the server's user, through a kernel or a terminal. So authentication is the main boundary, and the main class of defect we want found is a way for someone without the token, the password or the login cookie to act as the user. The server follows the security model in `docs/source/operators/security.rst`.

Untrusted input comes from:

- anyone who can reach the port: requests before authentication, the `Host`, `Origin`, `Referer` and `Cookie` headers, and WebSocket upgrades;
- web pages on other origins that the user visits while logged in: cross-site requests and WebSocket connections, `<script>` and `<img>` tags that load server URLs, and links with a `next` parameter;
- files that someone else wrote and that the user opens through `/files/`, `/view/` or `/nbconvert/`;
- logged-in users: requests that try to leave `root_dir` or read hidden files, and requests that a custom `Authorizer` should deny;
- other users of the same host, who may try to read the server's log or its files in the Jupyter runtime folder.

The server promises:

- A request needs the token, the password or a login cookie, except for the handlers marked `@allow_unauthenticated`.
- A server that listens on a loopback address refuses requests whose `Host` header names another host, which blocks DNS rebinding.
- Requests other than GET, HEAD and OPTIONS need the XSRF token or the Jupyter token, and the server accepts other origins only through `allow_origin` or `allow_origin_pat`.
- Scripts in files served by `/files/`, `/view/` and `/nbconvert/` run in an opaque origin (a CSP or iframe `sandbox`).
- A request path cannot leave `root_dir`, and hidden files are refused unless `allow_hidden` is set.
- The token, the password and cookies stay out of the log.

## Components that matter most / least

Most (directories under `jupyter_server/`):

- `auth/`: the identity provider (token, password and cookie), login and logout with their redirects, the `@authorized` decorator and the `Authorizer`;
- `base/`: the checks in `JupyterHandler.prepare` (host, origin, XSRF and authentication), the security headers, the static file handlers and the WebSocket base class;
- `files/`, `view/`, `nbconvert/` and `kernelspecs/`, which serve file content (the default `/files/` handler is `AuthenticatedFileHandler` in `base/`);
- `services/contents/`: path handling, `root_dir`, hidden files, checkpoints, the trash and the notebook signature check;
- `services/kernels/` and `services/sessions/`: kernel WebSocket channels, the message serializers and the session database;
- `gateway/`, the client for a remote kernel gateway, which must apply the same authorization;
- `serverapp.py` and `log.py`: defaults, the runtime files that hold the token, the cookie secret and log scrubbing;
- `templates/`, the Jinja2 templates of the login and error pages.

[jupyter_server_terminals](https://github.com/jupyter-server/jupyter_server_terminals) serves `/api/terminals` and the terminal WebSocket. Jupyter Server installs it from PyPI, and defects in it are in scope.

Least: `examples/`, `docs/`, `tests/`, `pytest_plugin.py`, `static/` and `i18n/`.

## How to exercise it

The repository is at `/src`, installed in editable mode with the `test` extra, which brings ipykernel. The image runs as root, so a live server needs `--allow-root`.

- Tests: `cd /src && python -m pytest tests/auth tests/base`. Include a test in `tests/` that fails before the fix. The pytest-jupyter fixtures `jp_fetch` and `jp_ws_fetch` send authenticated requests; pass `headers={"Authorization": ""}` to send one without the token. `jp_server_config` sets server options. For the whole suite, add `--ignore tests/extension/test_launch.py`: its tests start a server without `--allow-root`, and as root they fail and leave `JUPYTER_TOKEN_FILE` set for the tests after them.
- A live server: `jupyter server --allow-root --no-browser --IdentityProvider.token=secret &`, then `curl -H "Authorization: token secret" http://localhost:8888/api/contents`.

## How you rate severity

When a finding matches no case below, use the level of its CVSS 3.1 base score. Where a listed advisory was published at another level, this list wins.

- Critical: an attacker with no token or password runs code, reads or writes files, or gets the token over the network, when the user only started the server with default settings.
- High:
  - an OS credential, such as the Windows password hash, disclosed without authentication (GHSA-hrw6-wg82-cm62);
  - the token, the password or a login cookie sent to another site by Jupyter Server code;
  - a script that runs in the server's origin after one navigation to a file that someone else wrote (GHSA-fcw5-x6j4-ccmp);
  - a logged-in user who reads or writes a file outside `root_dir` with a crafted path in a request, such as to the contents API or `/files/` (GHSA-5789-5fc7-67v3). Reaching the file through a symbolic link, or through a kernel or terminal that the user may use, does not count;
  - a logged-in user who gets execution or write access that the `Authorizer` denies (GHSA-354v-3q48-cv69, GHSA-p6gg-pvcp-hw66).
- Medium:
  - an open redirect (GHSA-grfj-wjv9-4f9v, GHSA-9f66-54xg-pc2c, GHSA-qh7q-6qm3-653w, GHSA-r726-vmfq-j9j3), even when a frontend can chain it into a token leak;
  - a secret written to the log, such as cookies (GHSA-p737-p57g-4cpr) or the token in a `Referer` (GHSA-c3mw-737p-c7g2);
  - another site that reads parts of the user's files by loading them in a `<script>` tag (GHSA-64x5-55rw-9974);
  - hidden files read while `allow_hidden` is off (GHSA-q874-g24w-4q9g);
  - a bypass of `allow_origin` or `allow_origin_pat` (GHSA-24qx-w28j-9m6p);
  - a login that stays valid after the password changes (GHSA-5mrq-x3x5-8v8f);
  - a request without the token that crashes the server, or makes it keep memory or disk space that it never frees.
- Low: information that a logged-in user already has, such as paths in a traceback (GHSA-h56g-gq9v-vc8r).

A web page that the user visits while logged in, and that runs code, reads or writes files or gets the token through a cross-site request, a cross-site WebSocket or DNS rebinding, is critical or high by its CVSS score.

A defect that only a user with kernel or terminal access reaches counts only where the operator denies that user kernels and terminals, for example with a custom `Authorizer`, and the report names that setting. The `root_dir` and hidden-file cases above count without it. Every report states its preconditions: the version, the settings, the platform, and each action the user takes.

## Anything to leave alone

- Code that a logged-in user runs through kernels and terminals with the default `AllowAllAuthorizer`. This is the design.
- Settings that turn a protection off: an empty token and password, `disable_check_xsrf`, `allow_origin = "*"`, `allow_remote_access`, `nbconvert_csp_sandbox = False` and `allow_hidden`.
- Configuration files, installed server extensions, installed kernels and kernel specs, and the kernel gateway that the operator configured, which are trusted.
- Files outside `root_dir` that the server uses by design, such as the trash and a configured checkpoint folder.
- Plain HTTP on the network: TLS is the operator's choice.
- Other local processes that connect to the kernel ports. `KernelManager.transport_encryption` is the opt-in protection.
- Load from a logged-in user, such as large files or many kernels.
- Load that stops when the requests stop, such as a flood of requests or guesses of the token or the password. Rate limits belong in front of the server.
- Defects in jupyterlab_server, nbconvert, jupyter_client, nbformat, Tornado and other packages, unless the fault is in Jupyter Server code.
