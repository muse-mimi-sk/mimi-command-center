# MIMI LABS Command Center

Mobile-first PWA for the MIMI LABS project portfolio.

## Live project register
- `data.json` is the central registry committed to this repository.
- The dashboard fetches the latest register on opening, on manual refresh, and every five minutes.
- The service worker refreshes the register from the network first and falls back to its cached copy offline.
- When a relevant ChatGPT conversation establishes a durable change, the assistant can update `data.json` in GitHub. This is assistant-driven, not a background integration that reads every ChatGPT conversation.
- ChatGPT history is not automatically accessible to this static website. Exact conversation links must be added when known.
- Edits made inside the dashboard are saved locally on the current device only. Export JSON to back them up; they do not push to GitHub.

See [SYNC_PROTOCOL.md](./SYNC_PROTOCOL.md) for the update rules.

## Features
- Slovak mobile-first overview, projects, tasks, blockers and history.
- Edit project stage, priority, progress estimate, next action, blocker, repository and optional direct ChatGPT conversation URL.
- Local browser storage and JSON export.
- Offline cache and GitHub Actions deployment workflow.

## Publish with GitHub Pages
1. Open [repository Pages settings](https://github.com/muse-mimi-sk/mimi-command-center/settings/pages).
2. Select **GitHub Actions** as the build and deployment source.
3. This repository is private. GitHub Free generally requires a public repository for GitHub Pages; a paid plan may allow Pages from a private repository. Do not change visibility unless you explicitly want the source public.
4. Push to `main` or run the workflow under Actions.
5. Open the published Pages URL in Android Chrome and choose **Add to Home screen** / **Install app**.

## Backup
Use **Záznamy → Export JSON**. Browser-local data can be lost if site data is cleared.
