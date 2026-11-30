# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.19.x | Yes |
| Older | No |

Only the latest minor release receives security fixes. Upgrade before reporting.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately through [GitHub security advisories](https://github.com/thzero/library_server_validation_joi/security/advisories/new). Include:

- the version of `@thzero/library_server_validation_joi` affected
- a description of the problem and its impact
- steps or code to reproduce it

You should get an acknowledgment within 7 days. Once a fix is released the advisory is published with credit to the reporter, unless you ask otherwise.

## Deployment notes

- Store the value `check` returns in `results`, not the raw input, so the trimming and length limits that were checked apply to what is stored.
- The bundled URL schemas accept only `http` and `https`. Apply the same restriction in your own schemas for any URL rendered as a link or image.
- Rich text fields such as news articles must be escaped when rendered.
