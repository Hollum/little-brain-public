# Little Brain: public files

This repository holds what is public of Little Brain: the releases of its MCP server,
`memory-server`, and its skills for coding agents. The source is private. Everything here is
published from it, so do not edit these files here: a change is made in the source and published
again.

## Install the MCP server

In a terminal, on macOS 14.2 or later (Apple Silicon or Intel) or Linux on x86_64:

```sh
curl -fsSL https://github.com/Hollum/little-brain-public/releases/latest/download/install.sh | bash
```

It installs for your user only, with no administrator rights, and checks the download against the
release's `SHA256SUMS`. Then install the transcription model. It says the size and asks first:

```sh
memory-server setup
```

Then print the line that connects Claude Code, Codex or another MCP client:

```sh
memory-server connect
```

From version 0.4.0 the program updates itself. While it runs, it looks once a day for a new
version, checks its signature, and installs it when nothing is going on. `memory-server update`
updates now, and `memory-server update off` turns this off. On version 0.3.0 or older, run the
install command again once.

To remove the program and keep your memory:

```sh
curl -fsSL https://github.com/Hollum/little-brain-public/releases/latest/download/install.sh | bash -s -- --uninstall
```

## Install the Little Brain skill

The [little-brain skill](skills/little-brain) covers recording, transcription, sharing, live
visual notes, memory and setup. Install it in a project with the
[skills CLI](https://github.com/vercel-labs/skills), from that project's folder:

```sh
npx skills add Hollum/little-brain-public
```

The skill calls the server's tools, so the agent must also be connected to the server
(`memory-server connect`). Claude Code can also load the skill from the server, if you allow it when
it asks. A copy installed with the command above doesn't depend on that. Try `/little-brain start` to record or ask what was decided in a meeting. The command name can include the server name.

Each release's archive carries `THIRD-PARTY-NOTICES.txt`, the licences of the software the program
includes.
