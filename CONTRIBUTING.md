# Contributing to shopify-speed-bloat-auditor

Thank you for your interest in contributing! This project is open-source under the MIT License and welcomes bug reports, feature suggestions, and pull requests.

## How to Contribute

1. **Report Issues**: Open a GitHub Issue with a clear description, reproduction steps, and your Node.js / Playwright version.
2. **Fork & Branch**: Fork the repository and create a feature or fix branch (`git checkout -b fix/your-topic`).
3. **Code Changes**: Keep changes focused, preserve CLI backward compatibility, and test against a live or staging Shopify storefront.
4. **Pull Request**: Open a Pull Request describing the problem solved, how you tested it, and any CLI output changes.

## Scope & Standards

- Avoid adding heavy runtime dependencies where Playwright/Chromium APIs suffice.
- Never commit real store credentials, API keys, or private merchant data.
- Keep documentation in `README.md` in sync with any new CLI flags or audit checks.
