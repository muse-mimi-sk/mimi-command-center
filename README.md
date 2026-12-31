# MIMI LABS Command Center

Mobile-first PWA for tracking the MIMI LABS portfolio, tasks and blockers.

## Features
- Slovak mobile-first overview, projects, tasks, blockers and history.
- Edit project stage, priority, progress estimate, next action, blocker, repository and optional direct ChatGPT conversation URL.
- Local browser storage, JSON export and basic offline cache.
- GitHub Actions deployment workflow for GitHub Pages.

## Data boundary
This MVP does **not** read or synchronize ChatGPT conversations automatically. Add a direct conversation URL to a project manually. Initial progress percentages are estimates, not measured results; review them before relying on them.

## Publish
1. Open Settings -> Pages.
2. Select GitHub Actions as the build and deployment source.
3. This repository is currently private. GitHub Free generally requires a public repository for GitHub Pages; a paid plan may allow Pages from a private repository. Do not change visibility unless you want the source public.
4. Push to main or run the workflow under Actions.
5. Open the published Pages URL on Android Chrome and choose menu -> Add to Home screen / Install app.

## Backup
Use Záznamy -> Export JSON. Data is stored in this browser on this device; clearing browser site data can remove it.