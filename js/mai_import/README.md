# mai_import

Hapi plugin that imports Motion Artefact Index quantification results from completed clusterpost jobs.

## Install

```bash
cd js/mai_import
npm ci
```

Runtime dependencies include `@hapi/boom`, `bluebird`, `joi`, and `underscore`. Dev dependencies include `lab` and `clusterpost-lib` (used by the integration test).

## Plugin registration

`index.js` registers the package as a Hapi plugin and mounts routes from `mai.routes.js`. Register it on a Hapi server that already exposes clusterpost provider methods (`server.methods.clusterprovider.*`).

```js
server.register(
  {
    register: require("./index"),
    options: conf
  },
  function (err) {
    if (err) throw err;
  }
);
```

Exact registration style depends on your Hapi major version; pass the same `conf` object your clusterpost host uses.

## HTTP API

### `PUT /mai/quantification/{id}`

- **Auth:** token strategy, scope `clusterpost`
- **Params:** `id` — alphanumeric clusterpost job document id
- **Behavior:** loads the job, reads the first output attachment (typically `mai.json`), parses it as JSON, and uploads it through `clusterprovider.uploadDocuments`. Returns 404 if the attachment is missing.

Implemented in `mai.handlers.js` as `importQuantification`.

## Configuration (tests / clients)

Scripts that talk to clusterpost (including `test.js`) load:

1. `conf.my.json` if present in the working directory
2. otherwise `conf.json`

```json
{
  "user": {
    "email": "you@example.com",
    "password": "your-password"
  },
  "url": "http://localhost:8180"
}
```

Prefer `conf.my.json` for real credentials.

## Tests

CI-safe syntax check (default; no live server):

```bash
npm test
```

This runs `node --check` on the plugin sources and `test.js`.

Integration test against a live clusterpost server (login, list DONE `mai` jobs, call the quantification endpoint):

```bash
npx lab -v -m 200000 test.js
```

Requires a reachable `conf.url` and valid `conf.user` credentials.
