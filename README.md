# PocketMemo: public files

This repository holds what is public of PocketMemo: the releases of its MCP server,
`pocketmemo-server`, and its skills for coding agents. The source is private. Everything here is
published from it, so do not edit these files here: a change is made in the source and published
again.

## Install the MCP server

In a terminal, on macOS 14.2 or later (Apple Silicon or Intel) or Linux on x86_64:

```sh
curl -fsSL https://github.com/Hollum/little-brain-public/releases/latest/download/install.sh | bash
```

It installs for your user only, with no administrator rights, and checks the download against the
release's `SHA256SUMS`. Then:

```sh
pocketmemo-server setup      # installs the transcription model (it says the size and asks first)
pocketmemo-server connect    # prints the line that connects Claude Code, Codex or another MCP client
```

Run the install command again to update. To remove the program and keep your memory:

```sh
curl -fsSL https://github.com/Hollum/little-brain-public/releases/latest/download/install.sh | bash -s -- --uninstall
```

## Install the skills

The skills in [`skills/`](skills) tell an agent how to record, ask the memory, save to the wiki,
and set up or fix PocketMemo. Install them into one project with the
[skills CLI](https://github.com/vercel-labs/skills), from that project's folder:

```sh
npx skills add Hollum/little-brain-public
```

The skills call the server's tools, so the agent must also be connected to the server
(`pocketmemo-server connect`). A client that loads skills from the MCP server, as Claude Code
does, already gets them from there.

Each release's archive carries `THIRD-PARTY-NOTICES.txt`, the licences of the software the program
includes.
