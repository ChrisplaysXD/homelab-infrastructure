# Security Policy

## Reporting

Do not publish vulnerabilities, credentials, tokens, private endpoints, or customer information in a public issue. Report suspected security problems privately through the repository's private vulnerability reporting feature when available.

## Secret handling

- Never commit real credentials, private keys, tokens, or certificates.
- Use placeholders in documentation and example files.
- Rotate a secret immediately if it is exposed.
- Store runtime secrets in a secret manager or protected environment file.

## Supported versions

This repository contains documentation and sanitized examples. Security fixes are applied to the main branch.
