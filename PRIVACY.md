# Privacy Policy — GitHub PR Monitor

Effective date: December 21, 2026

GitHub PR Monitor is a Chrome extension that watches GitHub pull requests where you are a reviewer, assignee, or author and shows them in the toolbar popup with optional desktop notifications. It is open source at [github.com/Kcharle/github-pr-chrome-extension](https://github.com/Kcharle/github-pr-chrome-extension).

## Data the extension handles

**GitHub token.** You paste a GitHub personal access token into the extension's settings. The token is stored in Chrome's local extension storage on this device and is sent only to `api.github.com` as the `Authorization` header for requests you configure it to make.

**Settings.** Repository names, your GitHub username, notification preferences, poll interval, and page-tweak toggles are stored in Chrome extension storage. Settings other than the token may sync between your own Chrome profiles through Chrome Sync if you have Chrome Sync enabled.

**GitHub data.** Pull request titles, authors, comments, review states, commit and CI status, and change counts are fetched from `api.github.com` and `graphql` on your behalf and cached in local extension storage so the popup and notifications can show them.

**Pages on github.com.** On github.com pull request list pages, the extension's content script reads pull request numbers from the page and asks the extension's background worker for display data (diff counts, reviewers, latest comment author, new-commit status) for repositories you have chosen to monitor. That data comes from GitHub through the background worker; nothing is sent anywhere else.

## What the developer does not do

- No analytics, tracking, or telemetry.
- No data is sent to the developer or any server other than `api.github.com`.
- No personal data is sold, rented, or shared with third parties.
- No advertising is shown or used.

## Limited use

Data obtained through the extension is used only to provide its single purpose: monitoring your GitHub pull requests and showing the opt-in pull request list tweaks. It is not used or transferred for purposes unrelated to that purpose, or for determining creditworthiness or eligibility for lending.

## Deleting your data

Click **Disconnect** in the extension's Settings to clear the token and all stored settings and cached data. Removing the extension from Chrome also deletes its stored data.

## Contact

Questions about this policy: open an issue at [github.com/Kcharle/github-pr-chrome-extension/issues](https://github.com/Kcharle/github-pr-chrome-extension/issues).
