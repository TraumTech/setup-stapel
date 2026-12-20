# setup-stapel

GitHub Action: installs the [Stapel](https://stapel.sh) platform CLI and adds
the `stapel` command to `PATH`. Works on Linux and macOS runners.

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write   # the CLI signs in to the platform with the GitHub run token
    steps:
      - uses: actions/checkout@v7
      - uses: TraumTech/setup-stapel@v1
      - run: stapel builds publish --branch "${{ github.ref_name }}" --image "$IMAGE" "${{ github.sha }}"
```

The CLI version served by the platform installer
(`https://api.stapel.sh/cli/install.sh`) is installed — the same as with a manual installation.

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `api-url` | `https://api.stapel.sh` | platform API address the installer is fetched from |

## Versions

Workflows refer to the moving `v1` tag. After the action changes, the tag
is moved to the current `main` by manually running the `release` workflow
(Actions → release → Run workflow).
