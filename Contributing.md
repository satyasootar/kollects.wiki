# Contributing

1. Pick or open an [[issue](https://github.com/satyasootar/kollects/issues)](https://github.com/satyasootar/kollects/issues).
2. Branch from `main`: `feat/<name>`, `fix/<name>`.
3. Keep backend code in its feature module (`backend/src/modules/<feature>`), validate input with Zod.
4. Run tests (`npx vitest`) and lint (`npm run lint` in frontend) before pushing.
5. Open a PR linking the issue (`Closes #N`).

Never commit secrets or `.env` files. See `AGENTS.md` / `CLAUDE.md` in the repo for more conventions.