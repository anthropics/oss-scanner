# How we would like reports written

## Layout and length
- About one page, with these sections in this order: Summary, Affected add-ons, Attacker and preconditions, Details, Reproduction, Suggested fix.
- Start the title with the short add-on name in square brackets, as in our commit messages, for example "[ipcamera] Unauthenticated XXE in the ONVIF event servlet". The add-ons have different maintainers, and we route reports by this name.

## What every report should state
- The full bundle name (for example `org.openhab.binding.ipcamera`), and the class and method with the faulty code.
- Where the attacker is (internet through a relay, HTTP port, local network, cloud service, authenticated user) and whether any user action is needed.
- Whether the add-on is vulnerable in its default configuration, or which setting is required.
- Whether the issue was reproduced by running code or found by reading the source only.

## Style
- Plain, factual language. One root cause per report.
