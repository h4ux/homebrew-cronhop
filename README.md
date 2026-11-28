# homebrew-cronhop

Homebrew tap for [cronhop](https://github.com/h4ux/cronhop): cron for local, SSH and HTTP jobs, with a menu bar app, web UI and CLI. macOS and Linux.

```sh
brew install h4ux/cronhop/cronhop
```

Keep it running (macOS: menu bar app at login; Linux: background scheduler):

```sh
brew services start cronhop
```

The formula updates itself from cronhop's releases every 6 hours (see `.github/workflows/update.yml`). To update it right away: run the `update` workflow, or `./update.sh` locally.
