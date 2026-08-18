# Repository instructions

## Purpose
This TypeScript GitHub Action uploads application binaries and Maestro flow workspaces to Maestro Cloud, then optionally waits for results.

## Layout
- `action.yml` defines the action inputs and Node 20 entrypoint.
- `index.ts` orchestrates parameter parsing, workspace packaging, upload, outputs, and polling.
- Supporting `*.ts` modules handle API calls, archives, app validation, parameters, and status polling.
- `dist/index.js` is the bundled action artifact.

## Commands
- Install dependencies: `npm install`
- Build the action bundle: `npm run build`

## Constraints
Keep `action.yml` inputs, the TypeScript parameter handling, and the generated `dist/index.js` bundle in sync. Releases are performed with `npm run release <major.minor.patch>` as documented in `RELEASING.md`; that command commits, tags, and pushes, so do not run it for routine validation.
