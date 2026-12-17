# Mendix CLI

> **Public Beta.** Mendix CLI is in Public Beta, see [Release Status](https://docs.mendix.com/releasenotes/release-status/). Please work on a copy or a version control branch of your app, and review the changes before you commit them.

Mendix CLI (`mendix`) is a command-line tool for working with Mendix apps without Studio Pro. You can read, check, change, build and run an app from a terminal, a script or a CI pipeline. It also comes with an MCP server, so AI agents such as Claude Code, GitHub Copilot, Codex, Google Antigravity or Cursor can work on your apps too.

**[Documentation](https://docs.mendix.com/refguide/mendix-cli/)** | **[Get started](https://docs.mendix.com/refguide/mendix-cli/get-started/)** | **[Command reference](https://docs.mendix.com/refguide/mendix-cli/command-reference/)** | **[Report an issue](https://github.com/mendix/mendix-cli/issues)**

## Quick start

Prefer to let your coding agent do the setup? Paste this prompt into it. The agent follows the steps in [docs/install-with-agent.md](docs/install-with-agent.md) and asks you before it changes anything on your machine.

```text
Read https://github.com/mendix/mendix-cli/blob/main/docs/install-with-agent.md and execute the steps in it.
```

### 1. Install

On macOS or Linux:

```sh
curl -fsSL https://artifacts.rnd.mendix.com/mendix-cli/channels/install.sh | sh
```

On Windows (PowerShell):

```powershell
irm https://artifacts.rnd.mendix.com/mendix-cli/channels/install.ps1 | iex
```

From Studio Pro 11.18, the Studio Pro installer for macOS and Windows can also install Mendix CLI.

Open a new terminal and check the installation:

```sh
mendix --version
```

To update later, run `mendix update`. On Linux you need OpenSSL 3 (`libssl.so.3`). You don't need administrator rights.

For all options, including a specific release and uninstall, see [Install Mendix CLI](https://docs.mendix.com/refguide/mendix-cli/install/).

### 2. Connect your AI agent

```sh
mendix agents setup
```

Restart your agent afterwards, because it only picks up the new server when it starts. If the server doesn't show up, run `mendix agents doctor`, which checks each registration and names the fix.

### 3. Ask your agent to work on your app

Start your agent in the folder of your app and try a first request that makes no changes:

> Use Mendix CLI to open `./App.mpr` and summarize its modules, entities, and main user flows.

See [Get Started with Mendix CLI](https://docs.mendix.com/refguide/mendix-cli/get-started/) for a full first session.

### 4. Or use the command line

```sh
# Check an app and write a SARIF file
mendix app check path/to/App.mpr -w --sarif findings.sarif

# Show the upgrade plan, without writing anything
mendix app convert -p path/to/App.mpr --dry-run

# Create a new app
mendix app create --app-name MyApp --output-dir ./MyApp

# Build a portable package
mendix app build path/to/App.mpr -o build/App.zip

# Show all commands, or the commands of one group
mendix help
mendix help app
```

## Why Mendix CLI?

Mendix CLI lets you, your AI agents and your scripts work on Mendix apps. You or an agent can explore an app, try a change, see which errors it causes, and only save it when you are happy with the result.

- **Agent-ready.** One command, `mendix agents setup`, registers the MCP server with the AI agents on your machine, so you don't have to edit their configuration by hand.
- **Safe changes.** The app is held as one model in memory. Mendix CLI refuses changes that the Mendix metamodel can't represent and reports the errors each change causes, so an agent can try a change and then keep or drop it. Nothing is written until you, or the agent, save.
- **No Studio Pro needed.** You can explore, check, change, save, upgrade, build and run an app from a terminal.
- **Built for CI/CD.** Checks can write SARIF, JSON or compiler-style output, and the exit codes are documented, so a pipeline can act on them.
- **Compatible with `mx`.** The `mendix legacy` group runs the commands of the [mx command-line tool](https://docs.mendix.com/refguide/mx-command-line-tool/) with the same output and exit codes, so existing scripts keep working when you replace `mx` with `mendix legacy`.
- **Many Mendix versions.** It opens apps of Mendix 9.0 and above. `mendix --version` shows the versions your release can save, and the oldest version it can open.

## What you can do

### Work on an app with an AI agent

Run `mendix agents setup` once. It registers the MCP server with the agents it finds on your machine, and it also installs a `mendix` skill in the skills folder of each agent. After that you can ask your agent to explore, change, check and build your app.

### Check an app

`mendix app check` opens the app read-only and reports errors, warnings, deprecations and Best Practice recommendations, grouped by document. It doesn't need build tools, so it also works on a machine without a JDK.

### Upgrade an app

`mendix app convert` upgrades an app to a newer Mendix version. It backs up the original app first, and it doesn't ask for confirmation, so use `--dry-run` to see the plan without writing anything.

### Build and run an app

`mendix app build` creates a portable app package with MxBuild, and `mendix app run` builds the saved app and runs it locally. `mendix app test` runs the native testflows of an app, which works for Mendix 11.18 and later. These three commands need the build tools described below, and they only use the saved app, so unsaved changes are not included.

### Automate in CI/CD

You can fail a merge request on findings with `mendix app check --sarif findings.sarif --fail-on warning`. The SARIF file can then be read by GitHub code scanning and many editors, so the findings show up where your team already reviews code.

## Build tools

You can read, check, change and save apps without any extra software. To build, run or test an app you also need the following:

- A JDK of your app's Java version. Mendix CLI doesn't download Java, and it doesn't use the JDK that comes with Studio Pro.
- MxBuild and the Mendix Runtime of your app's Mendix version.

To get MxBuild and the Mendix Runtime, run `mendix toolchain download <version>` on Linux or Windows, or install Studio Pro of your app's version on macOS or Windows, because the Mendix CDN has no MxBuild for macOS. Run `mendix toolchain list` to see what Mendix CLI uses for each version.

## Commands

| Group              | Description                                                                                    |
| ------------------ | ---------------------------------------------------------------------------------------------- |
| `mendix app`       | Check, convert, create, build, run, and test an app.                                           |
| `mendix mcp`       | Run the MCP server (`mendix mcp serve`).                                                       |
| `mendix agents`    | Register Mendix CLI with your AI agents (`setup`, `list`, `doctor`, `remove`, `export-skill`). |
| `mendix skills`    | List, show, and search the skills the MCP server teaches agents with.                          |
| `mendix script`    | Run, check, and format Scheme scripts against an app.                                          |
| `mendix toolchain` | Manage the build tools (`list`, `find`, `set`, `download`).                                    |
| `mendix features`  | Turn Studio Pro features that change what Mendix CLI reports on or off.                        |
| `mendix legacy`    | Run the 26 supported commands of the `mx` command-line tool.                                   |
| `mendix update`    | Update Mendix CLI (`--check` only reports).                                                    |

Run `mendix help` for the full list, and `mendix help <group>` for one group. See the [command reference](https://docs.mendix.com/refguide/mendix-cli/command-reference/) for details.

## Limitations

- The checks don't cover everything Studio Pro checks yet, so a clean result doesn't prove that your app is valid. Open your app in Studio Pro to confirm.
- Mendix CLI doesn't support Studio Pro extensions yet, so results can differ from what you see in Studio Pro with extensions installed.
- Model checks don't replace tests. Test the behavior of your app in a running app, against a development or test database.
- Don't change the same app in Studio Pro and through an agent at the same time. While the agent works on an app, close it in Studio Pro, or use Studio Pro only to review it.
- Mendix CLI doesn't search or download Marketplace modules. Download the `.mpk` yourself and import it with `mendix legacy module-import`, or ask your agent to use the `mendix-modules` skill, which covers Marketplace modules and the Marketplace MCP server.

## Support

You can reach us in the following places.

| I want to...                      | Go to                                                                            | Notes                                                                 |
| --------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Ask a question or share feedback  | [Mendix Community Slack](https://mendixcommunity.slack.com/archives/C0CTA64201Z) | Join the workspace first if you aren't a member yet.                  |
| Report a bug or request a feature | [Issue tracker](https://github.com/mendix/mendix-cli/issues)                     |                                                                       |
| Get official support from Mendix  | [Mendix Support portal](https://support.mendix.com/)                             | Create a ticket with Mendix Support.                                  |

## Documentation

The documentation is on [docs.mendix.com](https://docs.mendix.com/refguide/mendix-cli/).
