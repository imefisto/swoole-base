# swoole-base

Shared Swoole base images (`ghcr.io/imefisto/swoole`) on top of `php:*-cli-alpine`.
One `Dockerfile`, one workflow (`.github/workflows/build.yml`). See README.md for tags and usage.

## Pipeline

Runs on PRs, pushes to main and weekly: build → smoke test → Trivy scan → push.
PRs stop before the push. A failed scan blocks publishing, so the old image stays on GHCR.

## Things to know

- `apk upgrade` is in its own layer after the compile layer. `APK_REFRESH` changes on each CI
  run to bust its cache; without that, the GHA cache would serve stale packages.
- The `Build` and `Push` steps must use identical `build-args`. Otherwise `Push` rebuilds
  and publishes an image that was not scanned.
- Libraries needed at runtime go in the first `apk add`; `-dev` packages go in `.build-deps`,
  which is removed.
- Actions are pinned by commit SHA with the version in a comment.
- GitHub disables the scheduled workflow after 60 days without repo activity. Merging the
  monthly Dependabot PR helps prevent that. If it happens, re-enable it in the Actions tab.
- When changing versions, update the workflow matrix and the README table together.

## When the scan fails

It only reports HIGH/CRITICAL issues that have a fix. Read the Trivy table first:

- Alpine package: re-run the workflow; `apk upgrade` should pick up the fix. If it does not,
  check that the fixed version is in the repo for the image's Alpine release.
- Anything else (e.g. composer): it comes from another image or a pinned version; bump that.

Do not lower the severity or add ignores just to get a green run.

## Local check

```bash
docker build --build-arg PHP_VERSION=8.3 --build-arg SWOOLE_VERSION=5.1.8 -t swoole:test .
docker run --rm swoole:test sh -c 'php -v && php -m && composer --version'
```

Add `--no-cache` to refresh Alpine packages locally.
