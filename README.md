<div align="center">
  <p><img src="https://static.put.io/images/putio-boncuk.png" width="72" alt=""></p>
  <h1>put.io Sync</h1>
  <p>Keep a folder on your computer in sync with your put.io account from the command line.</p>
</div>

## Install

[Download the latest release](https://github.com/putdotio/putio-sync/releases/latest)
or install on macOS with [Homebrew](https://brew.sh/):

```sh
brew install putdotio/tap/putio-sync
```

Prefer a desktop app? Use [Sync Desktop](https://github.com/putdotio/putio-sync-desktop)
on macOS or Windows.

## Sync a folder

Sync works in both directions between `~/putio-sync` and `/putio-sync` in your
account. It creates missing folders and keeps watching for changes.

Supply your OAuth access token as `PUTIO_TOKEN` from your secret manager.
Run this in the same shell:

```sh
PUTIO_Password="token/${PUTIO_TOKEN:?Set PUTIO_TOKEN first}" putio-sync
```

The [token prefix](./config.go) replaces the need for a username and password.
Press Ctrl+C to stop syncing.

## Migrate from the old Homebrew tap

If you installed from `putdotio/putio-sync`, switch to the current tap:

```sh
brew uninstall putio-sync
brew untap putdotio/putio-sync
brew install putdotio/tap/putio-sync
```

## Docs

- [Contributing](./CONTRIBUTING.md)
- [Security](https://github.com/putdotio/.github/blob/main/SECURITY.md)

## License

[MIT](./LICENSE)
