# Sanitization

This repository is public. The source repositories are private for client, security and commercial reasons. Before publishing anything here, I remove or replace the following:

## Removed

- API keys, tokens, passwords, signing secrets and environment values
- Cloudflare account IDs, zone IDs, bucket names and internal hostnames
- Email addresses, phone numbers, user names and other personal data
- Client data, customer records, leads, campaign data and private screenshots
- Internal URLs, webhook URLs, Slack channel IDs and mailbox addresses
- Proprietary business rules that belong to a client
- Anything that could identify a client's internal system without permission

## Kept

- Architecture diagrams and module boundaries
- Engineering decisions and trade-offs
- Failure modes and how they are handled
- Testing and CI gate design
- Small illustrative snippets and contract shapes
- Private repository file paths as references, not links to private code
- Public product names and public website URLs

## Before making a private repository public

1. Run a secret scan on the current tree and the full git history (`gitleaks detect`).
2. Remove `.env` files, credentials, tokens, account IDs and internal URLs.
3. Replace client names or data if permission is not explicit.
4. Check screenshots, fixtures, seed data and test snapshots for personal data.
5. Review commit messages and old branches for sensitive context.
6. Ask a second person or a model with clean context to review the diff.

## Interview walkthroughs

I can walk through the private repositories live, show the file paths referenced in each case study, and share read-only access where the client allows it.
