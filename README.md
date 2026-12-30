# BookshelfNG on StartOS

[User instructions](instructions.md) · [Build and verify](#build-and-verify) · [Update procedure](UPDATING.md) · [Backup definition](startos/backups.ts) · [Checks](#security-scanning)

**Legacy package.** BookshelfNG development has ended. Back up the database and library and record your metadata provider before using the [migration guide](https://github.com/snapetech-org/chaptarrng/blob/main/docs/MIGRATE_FROM_BOOKSHELFNG.md). Keep the original service stopped during a migration.

## Package and storage

This wrapper packages [BookshelfNG](https://github.com/snapetech-org/bookshelfng)
using `docker.io/snapetech/bookshelfng:hardcover-v0.4.21.37` for x86_64 and
aarch64 StartOS systems. It persists the application database at `/config`,
the library at `/books`, and download files at `/downloads`.

## Build and verify

Use the Start9 SDK and Docker in a packaging workspace.

```sh
npm ci
npm run check
npm run build
make
start-sdk verify s9pk bookshelfng.s9pk
```

The wrapper uses StartOS SDK 4.0.0 and its dependency builder API. `npm ci` installs the checked-in lockfile; regenerate it from a clean dependency tree when upgrading the SDK to avoid retaining obsolete bundled tools.

The package must be sideload-tested on StartOS before marketplace submission.
Start9's current submission path is the wrapper-repo link plus package details
sent to `submissions@start9labs.com`.

Upstream: <https://github.com/snapetech-org/bookshelfng>

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. GitHub Actions Semgrep and Trivy scans run only on private ephemeral JIT runners. CodeQL is allowed. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
