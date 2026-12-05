# glitchr-studio/ci

The shared CI of the omni families' PHP packages (omnisense/omnibase, omnibridge/*, omniauth/*, omnisearch/*, glitchr/typesense-bundle).

- `image/php-8.4/Dockerfile`: **ghcr.io/glitchr-studio/php:8.4**, PHP 8.4 with Composer, PHPStan and every extension the suites need (intl, zip, gd, bcmath, ftp, xsl, exif, imagick, igbinary, git2; pdo_sqlite, curl, sodium from the official image). Built and published by `.github/workflows/image.yml` on a change, by hand and monthly. Tags: `8.4` and `8.4-<commit>`.
- `.github/workflows/php-package.yml`: the reusable workflow a package calls from its own `.github/workflows/ci.yml`. One job in that image: the package installed alone (no site, no `--ignore-platform-reqs`, dependencies resolved afresh), `composer validate`, PHPUnit, PHPStan against the package's `phpstan-baseline.neon` (new violations fail, listed in the log as `file:line:message`, then annotated, with no character beyond the BMP for the runner to cut in half; without a baseline the run uploads one as the artifact `phpstan-baseline`), then the package installed into an empty project without its require-dev and with no Composer plugin allowed, and a class autoloaded from there.

```yaml
name: ci
on:
  push:
  pull_request:
  workflow_dispatch:
jobs:
  package:
    uses: glitchr-studio/ci/.github/workflows/php-package.yml@main
    with:
      smoke-class: Omnibridge\Runtime
      # typesense-image: typesense/typesense:30.0.rca41   # a Typesense server beside the job
      # phpunit-args: --testsuite unit
```

- `.github/workflows/php-release.yml`: the release, on a pushed tag `vX.Y.Z`, after the package's CI passed on that tag: the tag checked as a version, the tagged commit on a branch `extra.branch-alias` names and the version in that alias's series (`v1.2.0` on `1.x`: `1.x-dev`), the notes taken from the package's `CHANGELOG.md` section for it (a pre-release falls back on `X.Y.Z`'s, `X.Y`'s, then `Unreleased`; a final release needs its own), the tag's source archive with its SHA-256 and a build provenance attestation, the GitHub release (pre-release for a suffixed tag or a 0.x version), and Packagist's `update-package` when the repository holds `PACKAGIST_USERNAME`/`PACKAGIST_TOKEN` (otherwise Packagist's GitHub integration or the maintainer's call picks the tag up; the packages carry no Packagist webhook of their own). How to release, step by step: [docs/releasing.md](docs/releasing.md).

```yaml
name: release
on:
  push:
    tags: ['v*']
permissions:
  contents: read
jobs:
  verify:
    uses: ./.github/workflows/ci.yml        # the package's own CI (on: workflow_call), on the tag
    permissions: {contents: read, packages: read}
  release:
    needs: verify
    permissions: {contents: write, id-token: write, attestations: write}
    uses: glitchr-studio/ci/.github/workflows/php-release.yml@<sha>
    secrets:   # by name: inherit passes nothing to another organisation's workflow
      PACKAGIST_USERNAME: ${{ secrets.PACKAGIST_USERNAME }}
      PACKAGIST_TOKEN: ${{ secrets.PACKAGIST_TOKEN }}
```

Callers pin both workflows to a commit of this repository (the provider template does); `@main` follows every change.

What it does not do: a version matrix. A package declares broad constraints and is tested on what they resolve to today, on PHP 8.4; the application's lock decides what runs.
