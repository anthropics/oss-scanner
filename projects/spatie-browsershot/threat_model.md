# Browsershot

Browsershot is a PHP library that drives Puppeteer and Chromium to render URLs or HTML as screenshots and PDFs and extract page content. Applications may pass URLs and HTML supplied by their users; remote pages, redirects, scripts, stylesheets, and images can be attacker-controlled.

## Trust boundaries

The important boundaries are PHP process construction in `src/Browsershot.php`, the options passed to `bin/browser.cjs`, browser navigation and request interception, local file access, temporary files, and writing rendered output. Review whether untrusted page content or URLs can escape into shell commands, read local files contrary to the library's restrictions, or bypass configured request restrictions.

JavaScript executing inside the rendered page is expected. Caller-supplied JavaScript, executable paths, browser arguments, output paths, and remote browser connections are privileged application configuration, not implicitly remote attacker input. A finding involving these settings should explain how an attacker controls them. Browsershot is not a substitute for operating-system isolation or an application-level network policy; distinguish a bypass of a configured restriction from unrestricted navigation requested by the caller.

## Exercising the project

The checkout and dependencies are in `/src`. Run `vendor/bin/pest` there as the `scanner` user. The scanner's tooling layer switches back to root, so in its shell use `runuser -u scanner -- vendor/bin/pest`. Tests use a local PHP fixture server started by `tests/Pest.php`; no Internet access is needed for those fixtures. Chromium, Puppeteer, Imagick, GD, and `pdftotext` are installed. The image provides an unprivileged user so Chromium need not run as root. Chromium sandbox support still depends on the host's namespace and sandbox permissions.

Assess severity using demonstrated attacker control and impact on the application host or other users. Separate vulnerabilities in this library from upstream Chromium or Puppeteer vulnerabilities.
