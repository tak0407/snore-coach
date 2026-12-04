# Repository Guidelines

## Project Structure & Module Organization

This is a Korean-language exercise coaching PWA built with static HTML, CSS, and JavaScript; there is no backend or dependency installation.

- `index.html` contains the UI, inline styles, exercise definitions (`ROUTINE`), timer/player logic, and local storage helpers.
- `sw.js` handles offline caching and service worker updates.
- `manifest.webmanifest` defines installation metadata; `icons/` contains PNG app icons.
- `README.md` describes the product. There is currently no test directory or automated test configuration.

## Build, Test, and Development Commands

- `python3 -m http.server 8000 --bind 127.0.0.1`: serve the repository locally; open `http://127.0.0.1:8000`.
- `http://127.0.0.1:8000/#demo`: open directly into the exercise player for visual checks.
- `node --check sw.js`: check service worker JavaScript syntax if Node.js is available; this does not check the inline application script.
- `git diff --check`: check changes for whitespace errors.

No build step, package scripts, formatter, or linter is configured. Deploy the static files together.

## Coding Style & Naming Conventions

Follow surrounding formatting: two-space JavaScript indentation, double-quoted strings, and semicolons. Use camelCase for functions and state, uppercase names for constants, and kebab-case CSS classes. Reuse existing helpers and player methods; keep small changes within the current single-page structure. Preserve Korean UI copy, semantic controls, focus handling, and ARIA attributes.

## Testing Guidelines

There is no testing framework or coverage threshold. Manually verify preparation countdowns, repetition/rest transitions, skipping, pause/resume, reload recovery, and narrow-screen layouts. Check completion below and at the 80% active-time threshold, duplicate daily records, and the 3 a.m. date boundary when changing tracking logic. Test offline reload after an online visit and inspect browser console errors. Document checks performed in the PR.

## Commit & Pull Request Guidelines

Existing commits use concise Korean descriptions of the change without mandatory prefixes. Follow that style and keep commits focused. PRs should explain the behavior change, include validation steps, link related issues when applicable, and provide screenshots for UI changes.

## Storage & Release Notes

Preserve existing `snore-coach` localStorage records when changing saved state. Increment `CACHE` in `sw.js` for each deployment and update `ASSETS` when cached files change. Keep asset URLs relative and retain the medical disclaimer and exercise safety guidance.
