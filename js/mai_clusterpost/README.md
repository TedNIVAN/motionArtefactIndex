# mai_clusterpost

Submit a Motion Artefact Index (`mai`) job to a [clusterpost](https://github.com/NIRALUser/clusterpost) server.

## Install

```bash
cd js/mai_clusterpost
npm install
```

Dependencies: `clusterpost-lib`, `minimist`.

## Configuration

Credentials and server URL are loaded from:

1. `conf.my.json` in the working directory (if present)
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

Use `conf.my.json` for local credentials so secrets stay out of git.

## Usage

```bash
node submitmai.js -f <image-file> -t <threshold>
```

| Flag | Meaning |
|------|---------|
| `-f` | Path to the input image file (uploaded as a job input) |
| `-t` | Threshold passed as the first MAI parameter |

Example:

```bash
node submitmai.js -f ./subject.nrrd -t 100
```

### What it does

1. Builds a clusterpost job with executable `mai`, parameters `[threshold, image basename]`, and expected outputs `mai.json`, `stdout.out`, and `stderr.err`.
2. Authenticates with `clusterpost.userLogin(conf.user)`.
3. Picks the first available execution server from `getExecutionServers()`.
4. Creates and submits the job via `createAndSubmitJob`, then prints the job id.

## Tests

No automated tests are defined (`npm test` exits with an error by design). Validate against a running clusterpost instance with a real image and credentials.
