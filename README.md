# FlowBoard

A Trello-style kanban board: boards, lists and cards you drag between columns, with labels, due dates, checklists, assignees and owner/member/viewer roles.

**Live:** https://ad1-stdio.github.io/flowboard-/

This repo holds the production build (static HTML, JS and CSS). Data is saved in your browser's localStorage, so no backend is needed.

## Run locally
```bash
npx serve .
```

## Deploy
Every push to `main` deploys to GitHub Pages through `.github/workflows/pages.yml`. (Settings → Pages → Source must be set to **GitHub Actions**.)
