# gil-mcp-bridge

Stdio to HTTP bridge for the Game Industry Library MCP server (TypeScript, ESM, Node 18 or newer). This repository is public.

## Commands

- Install: `npm ci` (the `prepare` script also runs `tsc`, so it rewrites `dist/`)
- Typecheck: `./node_modules/.bin/tsc --noEmit`
- Build: `npm run build`
- Smoke test: `node dist/index.js help`
- There is no test suite, linter or CI. Typecheck, build and the smoke test are the whole check.

## Conventions

- `dist/` is committed because `npx github:DerpBicycle/gil-mcp-bridge` runs it directly. After changing `src/`, run `npm run build` and commit `dist/` in the same commit. Never edit `dist/` by hand.
- No runtime dependencies: Node built-ins only.
- Every `npx github:` command in docs and examples carries `--allow-git=root` (npm 12 and newer fail with `EALLOWGIT` without it).
- The bridge only translates transport. No caching or rewriting of server responses.

## Gotchas

- `status`, `logout` and the bridge itself read `~/.gil/credentials.json`, which holds real tokens. For manual runs use a throwaway home: `HOME="$(mktemp -d)" node dist/index.js status`.
- Do not read, print or commit credentials, API keys or `.env` files. Use placeholders such as `gil_xxx`.
- `GIL_BASE_URL` points the bridge at another server.
