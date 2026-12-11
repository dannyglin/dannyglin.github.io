# Danny Lin’s portfolio

This personal site is a static React 19 app written in TypeScript. Vite bundles it for GitHub Pages. Tailwind CSS v4 and shared styles in `src/index.css` provide the theme.

## Working in the app

- Start with `src/lib/resume.ts` for profile facts, projects and photo metadata. Check résumé facts against `public/Danny_Lin_Resume.pdf`. Preserve intentional overrides documented in `CLAUDE.md`.
- Each tab has a section in `src/sections/`. Keep `src/lib/tabs.ts` and the section map in `src/App.tsx` in sync. Hash navigation supports deep links and browser history.
- Reuse the glass components and section shell in `src/components/`. Preserve the mobile controls, reduced-motion styles and CSS blur fallback. Keep animated PNG frames when editing sprites.
- Chat answers come from `src/lib/chat/portfolioAnswer.ts`. The optional WebGPU model classifies unmatched questions after a visitor loads it. Keep the model import lazy, display loading errors in the widget and retain the local answer path.
- Match adjacent TSX files for indentation, imports and naming. See the relevant design or asset section of `CLAUDE.md` for rationale.

## Checking a change

Use npm with the committed lockfile. CI uses Node 20. The locked Vite version requires Node 20.19+ on that release line.

| Command | Purpose |
| --- | --- |
| `npm ci` | Install locked dependencies |
| `npm run lint` | Run Oxlint using `.oxlintrc.json` |
| `npm run build` | Type-check both TypeScript projects and bundle into `dist/` |
| `npm run dev` | Serve the app locally for interactive checks |
| `npm run preview` | Serve the completed production build |

The package has no test or formatter script. Exercise changed interactions in a browser. For navigation changes, check direct hashes, Back/Forward and touch gestures. For chat changes, check an answer with the model unloaded and the affected optional-model path.

## Contributing and deployment

Recent commits use short imperative subjects. Use the PR template to record checks and any gaps. Pushes to `main` and manual dispatch run the existing Pages workflow. It publishes `dist/` at the domain root. Keep asset URLs compatible with that location. All bundled data and files under `public/` are public.
