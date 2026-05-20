## Cursor Cloud specific instructions

This is a static frontend-only React application (League of Legends website clone) built with Vite, Tailwind CSS, and React 18.

### Key commands

- `npm run dev` — Vite dev server at `http://localhost:5173/League-of-Legends-website-clone/`
- `npm run build` — production build to `dist/`
- `npm run lint` — ESLint (see caveat below)
- `npm run preview` — serve production build locally

### Caveats

- **Base path**: `vite.config.js` sets `base: '/League-of-Legends-website-clone/'` for GitHub Pages. The dev server serves from that subpath, not root.
- **ESLint config missing**: The repo has `npm run lint` defined but no `eslint.config.js` file committed. Running lint will fail with a config-not-found error. This is a pre-existing repo issue.
- **No backend or database**: This is a purely static SPA. No environment variables, secrets, or external services are required.
