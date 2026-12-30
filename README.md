# GeekFlavor Guide

A React + Vite + TypeScript app (scaffolded in Google AI Studio) that uses the Gemini API to guide flavor discovery.

## Install and run

```
npm install
cp .env.example .env.local   # set GEMINI_API_KEY
npm run dev                  # http://localhost:3000
```

## Scripts

- `npm run dev` start dev server
- `npm run build` production build
- `npm run preview` preview the build

## Configuration

`GEMINI_API_KEY` is read at build time by Vite. Note: it is inlined into the client bundle, so use a restricted key or move calls behind a server before deploying publicly.

## Structure

`App.tsx`, `components/`, `services/` (API calls), `constants.ts`, `types.ts`.

## License

MIT, see [LICENSE](LICENSE).
