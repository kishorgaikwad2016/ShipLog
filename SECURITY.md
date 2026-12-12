# Security Policy

## Supported Versions
Only the latest release of ShipLog receives security and stability updates.

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

1. Please **do not** report security issues in public GitHub issues.
2. Use **[Report a vulnerability](https://github.com/kishorgaikwad2016/ShipLog/security/advisories/new)** on this repository's Security tab. Your report stays private between you and the maintainer.
3. Include the ShipLog version, your macOS version and steps to reproduce.

## Security Architecture
- **Code signing:** every release is signed with Apple Developer ID, notarized by Apple and runs with the Hardened Runtime.
- **Secrets:** API keys, the GitHub token and webhook URLs are stored in the macOS Keychain, never in plain files.
- **Local-first:** ShipLog has no server, account or analytics. Network requests go only to the AI provider and publishing services you configure.
