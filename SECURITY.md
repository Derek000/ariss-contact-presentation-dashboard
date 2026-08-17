# Security and operational guidance

## Supported version

Security fixes are currently applied to the latest published release only.

## Threat model

This is a browser-based presentation application and is intentionally designed without a backend service, account system or embedded secrets. It nevertheless consumes third-party APIs, JavaScript and media over the Internet.

Key risks include:

- third-party service outage or API changes;
- compromised or unavailable CDN resources;
- malicious or incorrect imported event configuration;
- stale orbital elements when live CelesTrak retrieval fails;
- misleading presentation if host and RF-station locations are configured incorrectly;
- embedded-video failure or unexpected content changes;
- browser or network policy blocking remote content.

## Recommended deployment controls

- Use a current, patched browser.
- Run from a dedicated presentation computer where practical.
- Rehearse using the same network and browser that will be used during the event.
- Verify event time, host coordinates, RF-station coordinates, callsign and stream ID against authoritative ARISS information.
- Keep an independent authoritative ARISS schedule and direct video link available.
- Do not place credentials, API keys, personal information or sensitive event data in event JSON files.
- Treat imported JSON files as untrusted configuration and review their values before presentation.
- Do not use the dashboard as the sole source for RF operations, pass prediction or event timing.

## Reporting a vulnerability

Please open a GitHub issue for non-sensitive bugs. For a security issue that should not be disclosed publicly, contact the repository maintainer through an appropriate private channel rather than posting exploit details in a public issue.
