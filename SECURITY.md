# Security Policy

A Windows app that analyses Instagram accounts: alive/fake/suspicious verdicts, profile stats, CSV export.

## Reporting a vulnerability

Report vulnerabilities privately using GitHub's private vulnerability reporting for this repository (Security tab -> Report a vulnerability). Do not open a public issue for a suspected vulnerability, and never attach credentials, tokens or personal data to a report - redact first.

Especially in scope:

- Handling of Instagram credentials or session cookies - never attach them to a report
- Scraping behaviour that ignores rate limits or platform terms
- Exported CSVs leaking data beyond the account analysed

## Supported versions

The latest code on the default branch is supported. Fixes land there first.
This is a personal project; support is best-effort.
