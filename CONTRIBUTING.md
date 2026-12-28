# Contributing to WebLens

Thank you for your interest in contributing to WebLens! Contributions—bug reports, documentation improvements, tests, and new audit plugins—are welcome.

## Local Setup

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/aksharpatel007/WebLens.git
   cd WebLens
   npm install
   npm install --prefix frontend
   ```

2. Install Playwright browsers:

   ```bash
   npx playwright install
   ```

3. Run a local audit against a site you have permission to crawl:

   ```bash
   START_URL=https://your-site.com WEBSITE_ID=your_site RATE_LIMIT_MS=400 npm run dev
   ```

## Development & Verification

Before opening a pull request, run the relevant checks:

```bash
npm run lint
npm run format:check
npm run build
npm test
```

## Code Conventions

- ESM (`"type": "module"`) with `moduleResolution: "NodeNext"`. Use `.js` extensions on relative imports to TypeScript files (for example, `../engine/types.js`).
- Strict TypeScript: avoid `any` and update shared types in `src/engine/types.ts` when contracts change.
- Keep unit tests offline—use fixtures, mocks, or pure functions rather than live network requests.
- Do not commit generated artifacts (`dist/`, `reports/`, `downloads/`).

## Adding or Updating a Plugin

- Give each plugin a stable kebab-case `name`.
- Extend `BasePlugin` from `src/engine/BasePlugin.ts` and implement `applies(ctx)` and `run(phase, ctx)`.
- Register findings with `registerInfo`, `registerWarning`, or `registerError` (or call `register(ctx)` when audited with no finding).
- Add new finding codes to `FindingCode` in `src/engine/types.ts`.
- Register the plugin in `src/index.ts` and document any new environment variable in `README.md`.

## Submitting a Pull Request

1. Create a short-lived feature branch from `main`.
2. Keep changes focused and well-scoped.
3. Open a pull request describing what changed and how you verified it.
4. For co-authored commits, add a blank line at the end of the commit message followed by:

   ```text
   Co-authored-by: Collaborator Name <email@example.com>
   ```
