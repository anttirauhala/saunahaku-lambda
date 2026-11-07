# saunahaku-lambda
Lambda function to get sauna data

## Requirements
- Node.js 24 (LTS Krypton), latest tested: **24.22.1** — pinned in `.nvmrc` and `package.json` (`engines`).
  ```bash
  nvm install   # asentaa .nvmrc:n version
  nvm use       # vaihtaa Node 24:ään
  ```
- No npm dependencies (`index.mjs` is self-contained, ESM).

## Run locally
```bash
node -e "import('./index.mjs').then(async (m) => console.log((await m.handler({})).statusCode))"
```
