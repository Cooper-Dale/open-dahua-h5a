# Security Policy

## Supported Versions

Security fixes are applied to the latest release on the `main` branch:

| Version | Supported |
| :--- | :---: |
| `0.2.x` (latest release) | ✅ |
| `< 0.2.5` | ❌ *(upgrade recommended for `ConfigEntryAuthFailed` lockout protection)* |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities in public GitHub issues.

Instead, use **[GitHub Private Vulnerability Reporting](https://github.com/wojciehm/open-dahua-h5a/security/advisories/new)** on this repository to submit a confidential report directly to the maintainer. You can expect an initial response within 7 days.

## Protecting Your Camera Data When Opening Issues

When sharing logs, packet captures, or RPC outputs in public issues or pull requests:

- **Redact passwords, digests, session tokens, and RTSP credentials.**
- **Redact hardware serial numbers (`magicBox.getSerialNo`) and MAC addresses.**
- **Never upload raw `configManager.exportPackConfig` binary dumps (`.bin`)** to public issues—these flash configuration packs contain your camera's encrypted account hashes and Wi-Fi credentials.
