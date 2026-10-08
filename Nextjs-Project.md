# Next.js Project

This repository contains a Next.js application built with the App Router. The home page is implemented in `app/page.tsx`, and the shared document layout and metadata are in `app/layout.tsx`.

## Technology

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- Vercel Analytics and Speed Insights

## Run locally

Use Node.js and npm to install dependencies and start the development server:

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The main page can be changed in `app/page.tsx`.

## Available commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Build the application |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint |

## GitHub Pages

The published static site is available at [shub12-blip.github.io/nextjs](https://shub12-blip.github.io/nextjs/).

GitHub Actions builds and deploys the site from the `shub12-blip-issue-fix` branch using `.github/workflows/nextjs.yml`. The build uses Next.js static export and the `/nextjs` base path configured in `next.config.ts`.

To deploy an update, push changes to that branch and check the [GitHub Actions runs](https://github.com/shub12-blip/nextjs/actions/workflows/nextjs.yml).
