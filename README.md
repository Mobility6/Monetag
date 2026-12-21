# Monetag Integration

This repository contains files used for a Monetag website/service-worker integration.

## Repository contents

- `index.html` — verification markup and service-worker loader configuration.
- `shortcut.json` — repository shortcut metadata.
- `.github/` — GitHub configuration.
- `LICENSE` — license file currently present in the repository.

## Important maintenance notes

- Keep the Monetag verification value and service-worker configuration exactly as issued in the Monetag dashboard.
- Before changing the service-worker domain or zone ID, confirm the active values in the Monetag dashboard.
- Review third-party scripts and their permissions before deploying them to a production website.
- Never commit passwords, API keys, access tokens, private keys, or other credentials. Store deployment secrets in the hosting provider's secret manager.
- Test changes on a staging site before deploying them to a live website.

## Deployment

Deploy this repository only to the domain or hosting project intended for this Monetag integration. Confirm that the deployed verification file is reachable at the exact path required by Monetag.

## Status

This README documents the current repository structure. It does not certify that the integration is active, approved, or earning revenue.