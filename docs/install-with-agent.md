Help me install Mendix CLI (the `mendix` command) and connect it to my AI coding agents.

## Sources of truth

- Use the Mendix CLI README at https://github.com/mendix/mendix-cli and the install guide at https://docs.mendix.com/refguide/mendix-cli/install/ as the source of truth. Don't guess install URLs or flags.
- Once `mendix` is installed, `mendix help` and `mendix <group> <command> --help` win over anything you remember or read. If they disagree with the docs, tell me.

## Ground rules

- Work one step at a time. Show me each command before you run it, and tell me afterwards what it changed.
- Ask me before anything that needs administrator rights, deletes or overwrites something, costs money, changes a file outside the Mendix CLI folders, or takes a long time, such as a download of hundreds of MB. If a step asks for sudo or an administrator prompt, stop and ask, because the Mendix CLI install doesn't need either.
- Keep secrets out of this chat. Don't ask me to paste a token, and don't print or read out the `mcp-token` file in `~/.local/share/mendix-cli`, or `MENDIX_CLI_TOKEN` or `MENDIX_MCP_TOKEN`. If a step needs one, tell me which environment variable to set in my own terminal.
- Don't sign me up for anything, and don't touch my Mendix apps. This task is only about installing and connecting the tool.

## Steps

1. Ask me, one question at a time:
   - Which AI agents should be connected? The default is every agent that `mendix agents list` finds.
   - Do I only want to read, check, and change apps, or also build and run them? Building and running needs a JDK and the Mendix build tools.
   - Do I already have an app, and which Mendix version is it?

2. Check my machine. Report my OS, architecture, and shell, whether `mendix` is already on my PATH (`command -v mendix`, or `Get-Command mendix` in PowerShell), and the output of `mendix --version` if it is. On Linux, check that OpenSSL 3 (`libssl.so.3`) is there. On Windows, check that I have Windows PowerShell 5.1 or PowerShell 7. If Mendix CLI is already installed, skip to step 4 and run `mendix update --check` instead of installing again.

3. Install Mendix CLI. If I have Studio Pro 11.18 or above on macOS or Windows, mention that its installer can also install Mendix CLI, and ask which way I prefer. Otherwise use the install script.
   - macOS or Linux: `curl -fsSL https://artifacts.rnd.mendix.com/mendix-cli/channels/install.sh | sh`
   - Windows (PowerShell): `irm https://artifacts.rnd.mendix.com/mendix-cli/channels/install.ps1 | iex`
   - The script prints a license agreement URL before it installs. Show it to me and wait for my OK. Don't accept it for me.
   - The script adds `~/.local/bin` to my shell profile when it isn't on my PATH. Tell me which profile file that is and ask first. If I say no, add `-s -- --no-modify-path` after `sh`, and show me the line to add myself.
   - Mendix CLI installs for my user only, in `~/.local/share/mendix-cli` (`%LOCALAPPDATA%\mendix-cli` on Windows).
   - Open a new terminal afterwards, or call `~/.local/bin/mendix` by its full path, because the current shell doesn't see the new PATH yet.

4. Connect my agents.
   - Run `mendix agents list`, and then `mendix agents setup --dry-run`. A dry run exits with 1 when it has changes to make. That is not a failure.
   - Show me the output. Setup edits the configuration of each agent it finds, and it installs a short `mendix` skill in each agent's skills folder. Ask which agents I want, and use `--agents <names>` when it is not all of them.
   - Then run `mendix agents setup` (with `--agents` if needed), and tell me to restart each agent. For Claude Desktop that means quitting it fully, because closing the window is not enough.

5. Only if I want to build or run apps: set up the build tools.
   - Ask me for the app, and run `mendix legacy show-java-version <app>` to see which JDK it needs. Don't install a JDK without asking me. Mendix CLI doesn't download Java.
   - Run `mendix toolchain list` to see which build tools each Mendix version uses.
   - On Linux or Windows, `mendix toolchain download <version>` fetches MxBuild and the Mendix Runtime, about 850 MB. Ask me before you run it.
   - On macOS, the Mendix CDN has no MxBuild, so I need Studio Pro of my app's version. After I install it, run `mendix toolchain find`.

6. Verify the result, and don't call it done before this passes.
   - `mendix --version` prints a version.
   - `mendix agents doctor` exits with 0. An exit code of 1 means there is a finding, and each line names the fix.
   - `mendix update --check` says that I am up to date.
   - After I restart my agent, check that it lists the `mendix` MCP server (in Claude Code, `/mcp`), and ask it to open one of my apps read-only and summarize its modules.
   - Finish with a short table of what passed, what failed, and what I still need to do myself.

## If something fails

- `mendix: command not found`: open a new terminal. If that doesn't help, check that `~/.local/bin` is on my PATH and in the profile file my shell reads, or call `~/.local/bin/mendix` by its full path.
- `mendix --version` shows an older release: another `mendix` comes first on my PATH. Find it with `which -a mendix` (`where.exe mendix` on Windows) and ask me before you remove anything.
- `403` from `artifacts.rnd.mendix.com`: open `https://artifacts.rnd.mendix.com/mendix-cli/channels/beta.json`. If it opens, check the version I asked for. If it also returns `403`, something on my network may block the download, so stop and tell me.
- The install stopped halfway: run the script again, because that is also how it updates. To pin a release, add `-s -- --version <version>` after `sh` (the `-Version <version>` option on Windows). To start over, run the script with `-s -- --uninstall` (`-Uninstall` on Windows), which keeps my settings, and then install again.
- `mendix agents setup` fails with exit code 64: run `mendix agents doctor`, retry with `--agents <name>` for one agent at a time, and use `mendix agents remove` to undo a registration.
- The server is missing after a restart: run `mendix agents doctor`, and follow the fix on its line.
- A build or run reports missing build tools or Java: read the message, which names what is missing, and go back to step 5.
- Still stuck: stop. Give me the output of `mendix --version` and of the command that failed, with secrets removed, and point me to https://github.com/mendix/mendix-cli/issues.
