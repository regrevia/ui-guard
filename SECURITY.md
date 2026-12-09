# Security policy

## Supported versions

Security fixes are applied to the latest minor release in the repository and published through npm.

| Version | Supported |
| --- | --- |
| Latest 0.x release | Yes |
| Older 0.x releases | No |

## Reporting a vulnerability

Do not publish vulnerability details in a public issue. Create a private report at:

https://github.com/regrevia/ui-guard/security/advisories/new

Include the affected version, a minimal reproduction, likely impact, and suggested remediation when known. Do not send authentication tokens or real user data.

## Scope

The project provides a static source review aid and opt-in local browser checks. A finding is a review candidate, not proof of a vulnerability or of product correctness. A clean scan does not certify runtime security, native rendering, contrast, keyboard access, or data integration.

Package publication must not include credentials, `.npmrc`, local absolute paths, userdata, or machine-specific caches. Contributors should not add dependencies solely to simulate security automation. The package currently has no runtime npm dependencies; review changes to that boundary explicitly.

Report potentially dangerous execution in browser helpers, unsafe reading of paths outside the caller's explicitly selected roots, hard-coded demo data entering production, and leaked credentials. Conventional style suggestions and heuristic false positives are handled as ordinary bugs.