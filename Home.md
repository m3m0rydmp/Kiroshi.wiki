# Kiroshi documentation

Kiroshi is a local Linux/WSL dashboard for authorized bug bounty engagements. It
runs your installed tools, organizes recon data and optionally analyzes collected
evidence with Claude / your configured provider or Codex. Docker is not required.

## Start here

1. [Install Kiroshi and detect your tools](https://github.com/m3m0rydmp/Kiroshi/wiki/Installation).
2. [Create an engagement, preview a workflow and follow live execution](https://github.com/m3m0rydmp/Kiroshi/wiki/Dashboard).
3. Search and filter the asset cache; add exact-origin sessions when needed.
4. Prepare a selected engagement's context in **Agent handoff**, review it and
   explicitly start analysis with your chosen provider.

New workflows default to unlimited total jobs and targets per stage. Scope, rate,
individual tool timeouts and traffic holds still apply. AI is optional; scanner
completion is not proof of a vulnerability. Existing workflows retain saved limits.

## Guides

- [Installation](https://github.com/m3m0rydmp/Kiroshi/wiki/Installation)
- [Dashboard](https://github.com/m3m0rydmp/Kiroshi/wiki/Dashboard)
- [Traffic controls](https://github.com/m3m0rydmp/Kiroshi/wiki/Traffic-controls)
- [Notifications](https://github.com/m3m0rydmp/Kiroshi/wiki/Notifications)
- [Performance](https://github.com/m3m0rydmp/Kiroshi/wiki/Performance)
- [Business logic review](https://github.com/m3m0rydmp/Kiroshi/wiki/Business-logic-review)
- [Scaffold CLI](https://github.com/m3m0rydmp/Kiroshi/wiki/Scaffold-CLI)

## Source and credits

These pages are generated from the [versioned documentation](https://github.com/m3m0rydmp/Kiroshi/tree/main/docs).
For changes, edit the repository guides and follow [Wiki publishing](https://github.com/m3m0rydmp/Kiroshi/blob/main/docs/WIKI.md).

Kiroshi retains the MIT-licensed scaffold and methodology from
[0xcucumbersalad/hunt](https://github.com/0xcucumbersalad/hunt).
