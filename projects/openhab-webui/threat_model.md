# Threat Model

## Project and trust boundaries

openHAB Web UIs are the browser user interfaces of the openHAB home automation platform (Main UI, Basic UI, HABPanel, HABot and the CometVisu back end), together with the server components that serve them inside openHAB Core. openHAB Core provides authentication and the `user` and `administrator` roles. Security-relevant input may arrive through requests to the UI server components, or as data the UIs display in the browser, such as item states, labels and device-provided text. Treat data from remote clients, devices, bindings and other add-ons, and from the AI chat assistant, as untrusted. Content written by administrators, such as scripts, widgets and UI configuration, is trusted.

## Areas of interest

Prioritize vulnerabilities in the UI server components, especially file system access, request proxying and sending commands; cross-site scripting from untrusted data rendered in the browser or evaluated in widget expressions; and handling of access tokens and the login flow in the browser. Consider whether an issue can be reached by an unauthenticated or `user`-role client and whether it can affect administrators, the host or connected devices.

openHAB Core is enrolled in the OSS scanner separately. Issues in openHAB Core or third-party dependencies should be reported here only when the vulnerable behavior is caused by or reachable through this project's code. By default, clients without credentials get the `user` role, and `user`-role clients may send commands to items; avoid reporting these as vulnerabilities.

## Build and tests

The image builds the repository using openHAB Web UI's CI command `./.github/scripts/maven-build install -B -T 1.25C -U -Dspotless.check.skip=true -Dmaven.test.skip=true -Dfeatures.verify.skip=true`, which also builds the web apps. Tests are skipped during the build. The web apps' dependencies stay installed, so the Main UI unit tests can be run in the offline shell opened by `tools/check` with `npm run test:unit` in `bundles/org.openhab.ui/web`. Focus analysis on the source code and tests in this checkout; the scan runs without network access after the image is built.

## Severity guidance

Prioritize remote code execution, arbitrary file access, authorization bypasses that let a `user`-role client perform administrator actions, and stored cross-site scripting that untrusted data can plant in an administrator's browser. Consider required privileges, user interaction, deployment defaults and practical impact. Report denial of service and defense-in-depth weaknesses with severity proportionate to their reachability and impact.
