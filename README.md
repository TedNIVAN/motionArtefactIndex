# motionArtefactIndex

Motion Artefact Index (MAI) computes a motion-artefact score from 3D medical images (ITK). The repository includes the C++ algorithm and two Node.js helpers for submitting jobs to [clusterpost](https://github.com/NIRALUser/clusterpost) and importing completed results.

## Repository layout

| Path | Description |
|------|-------------|
| `src/` | C++ MAI executable (`mai`) built with CMake and ITK |
| `js/mai_clusterpost/` | CLI that submits an MAI job to a clusterpost server |
| `js/mai_import/` | Hapi plugin that imports MAI quantification results from completed jobs |

## C++ algorithm (`src/`)

The `mai` binary reads one or more 3D images, applies a threshold, analyzes slices for motion artefacts, and writes results (including `mai.json` when run via clusterpost).

### Build

Requirements: CMake, a C++ toolchain, and [ITK](https://itk.org/).

```bash
cd src
mkdir build && cd build
cmake ..
make
```

### Usage

```bash
./mai <threshold> <image1> [image2 ...]
```

## Node.js: submit jobs (`js/mai_clusterpost`)

Submits an MAI job to clusterpost with an input image and threshold.

```bash
cd js/mai_clusterpost
npm install
node submitmai.js -f /path/to/image.nrrd -t 100
```

See [`js/mai_clusterpost/README.md`](js/mai_clusterpost/README.md) for configuration and details.

## Node.js: import results (`js/mai_import`)

Hapi plugin that exposes `PUT /mai/quantification/{id}` to pull `mai.json` from a finished clusterpost job and upload it via the cluster provider.

```bash
cd js/mai_import
npm ci
```

Register the plugin with your Hapi/clusterpost server (see [`js/mai_import/README.md`](js/mai_import/README.md)).

## Configuration and credentials

Both Node packages load configuration in this order:

1. `conf.my.json` in the current working directory (preferred for local overrides; keep this file out of version control)
2. `conf.json` as a fallback

Expected shape:

```json
{
  "user": {
    "email": "you@example.com",
    "password": "your-password"
  },
  "url": "http://localhost:8180"
}
```

Prefer environment-specific `conf.my.json` (or your deployment’s secret store) for real credentials. Do not commit passwords.

## Tests

In `js/mai_import`, `npm test` runs a CI-safe syntax check of the package entry points (no live clusterpost server required).

```bash
cd js/mai_import
npm ci
npm test
```

Integration tests against a running clusterpost instance:

```bash
cd js/mai_import
npx lab -v -m 200000 test.js
```

`js/mai_clusterpost` does not define automated unit tests; exercise submission against a local clusterpost server manually.

## Continuous integration

GitHub Actions (`.github/workflows/ci.yml`) runs on pushes and pull requests to `master`: Node.js 20, `npm ci`, `npm audit --omit=dev`, and `npm test` in `js/mai_import`.

## License

Licensed under the [Apache License 2.0](LICENSE).
