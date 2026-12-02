# Security Policy

## Supported versions

Security fixes are provided for the latest published release only. Upgrade to
the latest release before reporting an issue; older releases do not receive
guaranteed backports.

## Reporting a vulnerability

Please report suspected vulnerabilities privately through GitHub's
[private vulnerability reporting](https://github.com/shio265/MoondropHID/security/advisories/new).

If private reporting is unavailable, open a public issue asking for a private
reporting channel. Do not include exploit details, proof-of-concept code,
device dumps, or other sensitive information in that issue.

Include in a private report, where possible:

- The affected package version or commit.
- The browser and operating system involved.
- A description of the security impact and steps to reproduce it.
- A minimal proof of concept, if needed to demonstrate the issue.

Please allow time for investigation and a fix before making vulnerability
details public. The maintainers will make a best effort to acknowledge and
investigate reports, but cannot guarantee a response or resolution timeframe.

## Scope

This policy covers the source, its published package, and the
repository's CI and publishing workflows. At runtime, the SDK accesses devices
through the browser's WebHID permission flow and communicates with supported
USB HID devices; it has no service-side component.

Issues limited to Tanchjim device firmware, browser or operating-system
vulnerabilities, or unrelated third-party software are outside this project's
scope. If they demonstrate a security impact in this SDK, please include that
impact in your report.
