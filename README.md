# Flappy Duck

A small Flappy Bird-style canvas game built as a Next.js 14 app and Farcaster mini app. Tap or click the canvas to make the duck jump and avoid pipes.

## Requirements

- Node.js 18 or newer
- npm

## Run locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. The game also works in a normal browser outside Farcaster; when opened inside the Farcaster client it calls `sdk.actions.ready()` through `@farcaster/frame-sdk`.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build (also used by CI) |
| `npm run start` | Serve the production build |
| `npm run lint` | Run Next.js linting |

## How it works

- `src/components/FlappyDuck.tsx` renders the 400×600 canvas, game loop, scoring and input handling.
- `src/app/api/frame/route.ts`, `game/route.ts` and `image/route.ts` serve the Farcaster Frame metadata, interaction responses and preview image.
- `src/app/page.tsx` sets the page metadata and Farcaster Frame tags.

## Deployment

The Frame metadata in `src/app/page.tsx` points at `https://flappy-duck-app.vercel.app`. Update those URLs (and `NEXT_PUBLIC_URL`) if deploying under a different host. The repository includes `vercel.json` with the Farcaster hosted-manifest redirect and CORS headers for the API routes.

## Tests

There is no automated test suite yet. CI (`.github/workflows/ci.yml`) runs `npm run build` on Node.js 20 to catch type and build errors.
