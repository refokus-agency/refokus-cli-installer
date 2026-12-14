# refokus-cli-installer

Gets a Mac ready to use the Refokus CLI (`refokus`). Open Terminal and run:

```sh
curl -fsSL https://raw.githubusercontent.com/refokus-agency/refokus-cli-installer/main/install.sh | bash
```

You need a GitHub account that belongs to the `refokus-agency` organization.
The installer opens your browser once to log you in to GitHub.

## What it does

[`install.sh`](install.sh) runs these steps, and skips each one that is
already done, so running it again is safe:

1. Checks that the machine is a Mac (Apple Silicon or Intel).
2. Installs the GitHub CLI (`gh`) into `~/.refokus/bin` when it is missing or
   older than 2.87.0. It downloads the public release from
   [cli/cli](https://github.com/cli/cli/releases) and checks it against the
   release's published checksums. A newer `gh` you already have is reused.
3. Installs `jq` 1.8.2 into `~/.refokus/bin` when there is no `jq` on your
   `PATH`. It downloads the binary for your Mac from
   [jqlang/jq](https://github.com/jqlang/jq/releases) and checks it against
   the release's published checksums. A `jq` you already have (Homebrew's,
   or the one macOS 15 and later ship) is reused.
4. Logs `gh` in to github.com with the `repo` and `workflow` scopes
   (`gh auth login --web`), or adds the missing scopes to an existing login
   (`gh auth refresh`).
5. Downloads the `refokus` binary for your Mac from the latest
   [refokus-cli](https://github.com/refokus-agency/refokus-cli) release into
   `~/.refokus/bin/refokus`. That repository is private, so the download uses
   your own `gh` login.
6. Adds `~/.refokus/bin` to your `PATH` in `~/.zprofile`, once, under the
   comment `# Added by the Refokus installer`.
7. Runs `refokus setup`.
8. When Claude Desktop is installed, downloads the refokus extension
   (`refokus.mcpb`) from the same release into `~/.refokus/refokus.mcpb` and
   opens it in Claude Desktop, which asks you to install it. The extension
   gives Cowork the `refokus` tools. It bundles no program of its own: it
   runs `~/.refokus/bin/refokus mcp`, so `refokus update` keeps it current.
   Without Claude Desktop the installer skips this step and says so; install
   Claude Desktop and run the installer again.
9. Tells you to open Claude Desktop, start a task in Cowork and connect the
   `~/Refokus` folder.

Open a new Terminal window afterwards so `refokus` is on your `PATH`. Update
the CLI later with `refokus update`.

If Cowork has no `refokus` tools, double-click `~/.refokus/refokus.mcpb` to
install the extension again. If Claude Desktop says the extension couldn't
start because its command wasn't found, `~/.refokus/bin/refokus` is missing:
run the installer again.

## What goes where

| Path                     | What                                             |
| ------------------------ | ------------------------------------------------ |
| `~/.refokus/bin/refokus` | The Refokus CLI                                  |
| `~/.refokus/bin/gh`      | The GitHub CLI, only when the installer added it |
| `~/.refokus/bin/jq`      | jq, only when the installer added it             |
| `~/.refokus/refokus.mcpb` | The refokus extension for Claude Desktop, only when Claude Desktop is installed |
| `~/.zprofile`            | Two lines that put `~/.refokus/bin` on `PATH`    |

Your GitHub login is stored by `gh` (in the macOS keychain), never by this
script. The script holds no token and ignores `GH_TOKEN` and `GITHUB_TOKEN`.

## Uninstall

1. Delete the binaries and the extension file:
   `rm -rf ~/.refokus/bin ~/.refokus/refokus.mcpb`. In Claude Desktop,
   remove the refokus extension under Settings > Extensions.
2. Remove the two lines under `# Added by the Refokus installer` from
   `~/.zprofile`.
3. Optional: log `gh` out with `gh auth logout --hostname github.com`.

`refokus setup` also clones the Refokus Home repository into `~/Refokus` and
installs its Claude Code plugins there. Delete `~/Refokus` to remove them.

## Development

CI runs `shellcheck` on `install.sh` and `secretlint` on every file. Run
`shellcheck install.sh` locally before you push. `install.sh` targets
`/bin/bash` 3.2, the version macOS ships.
