# MIMI LABS — Project sync protocol

The dashboard reads `data.json` from the same GitHub Pages origin on launch, on manual refresh, and every five minutes. The service worker requests this file from the network first and uses its cache only when offline.

## Source of truth
- `data.json` is the central project register maintained in the GitHub repository.
- ChatGPT conversations are the working source for new ideas, decisions, status changes, tasks and blockers.
- When a relevant conversation establishes a durable project change, the assistant updates `data.json` in a Git commit. This is assistant-driven synchronization, not a background ChatGPT account integration.
- The dashboard does not have permission to read ChatGPT history, and it does not push edits made in its UI back to GitHub.
- Browser edits are stored on that device only. Use Export JSON to back them up.

## Decision labels
- `approved`: explicitly accepted by the user.
- `idea`: proposal or unconfirmed concept.
- `pending`: awaiting a user decision.
- `paused`: intentionally paused.

## Project statuses
- `priority`, `active`, `planned`, `blocked`, `done`.

## Update discipline
1. Never turn a proposal into an approved decision without explicit approval.
2. Keep the next action concrete and short.
3. Keep blockers factual; do not invent progress.
4. Progress percentages are estimates unless supported by measured evidence.
5. Preserve project IDs so browser references remain stable.
6. Set `updatedAt` to an ISO 8601 timestamp whenever the central register changes.
7. Keep direct ChatGPT conversation links blank until an exact URL is known; never fabricate one.
