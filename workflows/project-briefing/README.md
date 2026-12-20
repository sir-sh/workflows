# Project briefing

Run three local checks for a Node or Composer project with a Sir build that includes `sir routine`. No inputs, shell, network, provider account or model calls are required.

Review the YAML and install it using the [registry instructions](../../README.md). Check that `sir list` shows `routine` before using this definition. Older versions do not have these built-in tasks.

```sh
sir run project-briefing --dry-run --non-interactive
sir run project-briefing --non-interactive
```

From the project root, Sir checks that at least one of `package.json` or `composer.json` exists and that every one present is a regular, unlinked JSON object of at most 1 MiB. For each root manifest it requires a corresponding local lockfile. Accepted names are `composer.lock` for Composer and one of `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock` or `bun.lockb` for Node. Run at the workspace root if packages share one lockfile. This checks presence only. Finally, Sir checks for at least 1 GiB free on the project volume.

The first failed check stops the run. No project files are changed. To track recurring results on macOS or Linux with PDO SQLite, run `sir routine add project-briefing --every=60` and invoke `sir routine tick` periodically from the same directory. Check `sir routine list --json` for the latest status and consecutive failures. Remove the schedule with `sir routine remove project-briefing`.
