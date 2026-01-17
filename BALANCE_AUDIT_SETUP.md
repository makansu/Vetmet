# Balance audit setup

This repository can host an automated balance-audit workflow.

## How to use
1. Add a list of account identifiers you own (one per line) into `accounts.txt`.
2. Add a script that queries the relevant system via its official API.
3. Add a GitHub Actions workflow under `.github/workflows/` to run the script on a schedule and upload reports as artifacts.

Note: Use official APIs (not web scraping) and scope checks to accounts you control.
