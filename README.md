# homebrew-cronhop

Homebrew tap for [cronhop](https://github.com/h4ux/cronhop): cron for local, SSH and HTTP jobs, with a menu bar app, web UI and CLI. macOS and Linux.

```sh
brew install h4ux/cronhop/cronhop
```

Keep it running (macOS: menu bar app at login; Linux: background scheduler):

```sh
brew services start cronhop
```

Or the Mac app (Cronhop.app, in Applications and Spotlight; the `cronhop` command comes with it):

```sh
brew trust h4ux/cronhop   # newer Homebrew asks this once for casks
brew install --cask h4ux/cronhop/cronhop-app
```

Use one or the other, not both. The app is signed ad hoc (not notarized), so the cask clears the download quarantine for you.

The formula and cask update themselves from cronhop's releases every 6 hours (see `.github/workflows/update.yml`). To update it right away: run the `update` workflow, or `./update.sh` locally.
