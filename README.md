# Bridgework — Skills-First Matching Engine

Bridgework matches skilled refugees to hiring partners by what they can actually do:
a person builds a skills passport, and the engine ranks open roles with a match score,
the reasons it fits, and the skills still missing.

Built with TanStack Start, React, TypeScript, Tailwind CSS and shadcn/ui.

## Run locally

```sh
npm install       # or: bun install
npm run dev       # or: bun run dev
```

Open the printed local URL.

## Checks and build

```sh
npm run test      # vitest — matching logic + routing tests
npm run build     # production build
npm run lint
```

## What is demo data

Every profile, employer, job and salary in this app is fictional and used only to
demonstrate the flow. The matching engine is real code: `src/lib/matching.ts` scores
skills (up to 70 points), languages (15), experience (10) and work mode (5), and a role
only appears when the person has at least one of its skills.

Saved jobs, applications and profile edits live in browser state
(`src/components/bridgework/demo-provider.tsx`), so the demo needs no external service
and no API keys.

## Deploy to Netlify

The build tool detects Netlify automatically and produces a static `dist/` folder plus a
server function in `.netlify/functions-internal/`, so Netlify needs no extra configuration.

1. Push this repository to GitHub (or upload the source ZIP to a new repo).
2. On Netlify: **Add new site → Import an existing project → GitHub → pick the repo**.
3. Confirm the settings — they come from `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node version: 22
4. Click **Deploy**. No environment variables or secrets are required.

Later deploys happen automatically on every push to the default branch.

If you prefer not to use Git, run `npm run build` locally and drop the project's
`dist/` and `.netlify/` folders into Netlify Drop — but the Git route is the reliable one
because the server-rendered pages need Netlify's build step.

## Project layout

```
src/
  lib/matching.ts        scoring + matching rules (pure functions, tested)
  lib/demo.ts            sample profiles, roles, employers
  components/bridgework/ the app's own UI pieces
  routes/                one file per page: /, /match, /roles, /saved,
                         /applications, /profile, /resources
netlify.toml             Netlify build + publish settings
```

## Built with

- TanStack Start
- TypeScript
- React
- Tailwind CSS
