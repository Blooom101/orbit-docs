# Orbit documentation

Source of [docs.orbitagents.com](https://docs.orbitagents.com), built with Mintlify. Every push to `main` goes live.

- `docs.json`: navigation, theme and redirects
- `start`, `concepts`, `use`, `reference`, `help`, `claude-education`: the pages

## Rules

- Write for founders without technical background. Short sentences, real examples.
- Check every claim against the app before you write it. Prices, credits and limits change.
- Update or merge an existing page before you add a new one.
- When you remove a page, add a redirect in `docs.json`. The app links to some pages directly.
- No em dashes.

## Preview

```bash
npx mint dev
```
