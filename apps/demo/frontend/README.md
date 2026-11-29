# Pyroshape demo frontend

SvelteKit builds a static SPA. Use Node.js 24 or later. Run `npm ci`, `npm run check`, and `npm run build` from this directory. The build writes to `../public/app`, where the PHP backend serves the app and its assets.

The interface uses Tailwind CSS 4 through its Vite plugin, with theme tokens in `src/app.css` and local Svelte components in `src/lib/components/ui`. Tailwind CSS 4 targets Chrome 111+, Safari 16.4+, and Firefox 128+. See the [demo README](../README.md) for the PHP server, database setup, and runtime environment.
