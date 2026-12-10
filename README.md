# imadbenmadi.github.io

Static copy of my portfolio, served at **https://imadbenmadi.github.io**.

The source lives in [imadbenmadi/Portfolio](https://github.com/imadbenmadi/Portfolio), which also runs the main site with its admin dashboard on [Vercel](https://imadbenmadi.vercel.app). This repo only holds the deploy workflow and a copy of the content.

## How it stays in sync

Every 6 hours (or on a manual run) [the workflow](.github/workflows/deploy.yml):

1. fetches the current content from `https://imadbenmadi.vercel.app/api/export`,
2. saves it to [`data/snapshot.json`](data/snapshot.json) and commits it if anything changed,
3. builds the Portfolio repo as static HTML from that snapshot and deploys it to Pages.

If the Vercel site is unreachable, the build uses the last committed snapshot, so this site keeps working on its own.

To publish a dashboard change right away: **Actions → Deploy to GitHub Pages → Run workflow**.
