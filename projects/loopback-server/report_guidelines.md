# How we would like reports written

## Layout and length

- Under one page, in this order: Summary, Affected code, What an attacker gains, Reproduction, Suggested fix.
- One root cause in each report.

## What every report should state

- The commit tested, and the file and line of the fault.
- What the attacker starts with: no account, an agent's credential, another person's account, or a web page.
- A reproduction that runs offline in the image, as a test where that is possible.
- What you could not confirm.

## Style

- Plain words. Say what happens before why it matters.
