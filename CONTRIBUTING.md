# Contributing

Contributions that improve reliability, accessibility, internationalisation, ARISS event usability and operational resilience are welcome.

## Before submitting a change

1. Keep the dashboard usable as a single `index.html` file where practical.
2. Do not add credentials, API keys, analytics or telemetry.
3. Preserve the distinction between the **host location** and **RF ground station**.
4. Do not imply that AREG, ARISS, NASA or another organisation supports a specific event unless that support is explicit.
5. Maintain graceful failure behaviour when a third-party service is unavailable.
6. Test with both Direct and Telebridge event configurations.
7. Test at common projector/display resolutions and narrow browser widths.
8. Verify keyboard navigation and readable status text.

## Pull requests

A good pull request should describe:

- the problem being solved;
- expected user impact;
- testing performed;
- any new external dependency or network endpoint;
- any security, privacy or operational implication.

## Coding approach

- Prefer clear vanilla JavaScript and minimal dependencies.
- Validate configuration inputs before use.
- Escape user-controlled text before inserting it into HTML.
- Avoid `eval`, dynamic script construction and inline execution of imported data.
- Keep failure states visible to the operator.
- Preserve backwards compatibility with exported event configurations where reasonable.
