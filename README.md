# challenge-git

A minimal Node.js HTTP server with one test, described in `package.json` as "A Git Challenge".

## What it does

- `GET /` returns the JSON text `{"msg":"hello"}`
- Any other path returns an empty response
- `test.js` starts the server and checks the `/` response

## Built with

- Node.js `http` module, with no runtime dependencies
- tape, jsonist and get-port-sync for the test
- standard is listed as a development dependency, but no script runs it

## Getting started

```bash
npm install
npm start
```

Run the test with `npm test`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `PORT` | Server port, 3000 if not set |

## Status and limitations

- Learning project from 2023. It uses older library versions.
- `test.js` requires `get-PORT-sync`, while the installed package is `get-port-sync`. On a case-sensitive file system the test needs `PORT` to be set, for example `PORT=3000 npm test`.
