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

Not every agent can read a skill from a server. Claude Code can from version 2.1.331
(`claude --version` shows yours). On a Team or Enterprise plan, or through a cloud provider such as
Amazon Bedrock, an administrator may have to turn it on first. These are Claude Code's own rules
and can change: see
[MCP skill availability](https://code.claude.com/docs/en/mcp#requirements-for-skills-from-mcp-servers). If your agent
doesn't find the skill, install it with the command above. That needs [Node.js](https://nodejs.org)
22.20 or newer.

## Get the newest Little Brain skill

The skill is the instructions your agent follows when it uses Little Brain. The newest is
version 2, and it comes with server 0.4.2.

The commands below go in Terminal, a program on your Mac: open it from Spotlight, paste one line at a
time, and press Enter.

**1. Update the server.** It normally updates itself. To be sure, run this in Terminal:

```sh
memory-server update
```

You don't have to wait for it. The server changes over when nothing has been going on for 2
minutes. If it takes longer, close any open transcript pages until the update is done. If
Terminal doesn't find `memory-server`, or `update` is an unknown command, run the install command at
the top of this page again.

**2. Update your copy, if you have one.** Skip this if you never installed the skill with
`npx skills`. Not sure? Go to your project's folder first: type `cd` and a space, drag the
folder from Finder into Terminal, and press Enter. Then run these, one at a time:

```sh
npx skills list
npx skills list -g
```

The first time, `npx` asks if it may install the tool `skills`: press Enter. If Terminal doesn't find
`npx`, or neither list shows a Little Brain skill, you most likely have no copy. Go to step 3. Claude
Code can load the skill from the server, if you allow it.

**If the first list shows `little-brain`,** you have a copy in this project. Run:

```sh
npx skills update little-brain -p
```

**If the second list shows it,** you have a copy for all projects. Run:

```sh
npx skills update little-brain -g
```

It worked if you see `Updated little-brain`. If you see `No installed skills found matching:
little-brain` instead, nothing was updated. If the list did show it there, the copy was put there
by hand. In a project, `npx skills add Hollum/little-brain-public` replaces it.

**If you see `ask-memory`, `record-session`, `save-to-wiki` and `set-up-and-fix`,** you have the
skills that `little-brain` replaced in December 2026. Swap them with the two lines below. If it was
the second list that showed them, add a space and `-g` to the end of both lines. The tool asks some
questions: press Enter to accept what it suggests.

```sh
npx skills remove ask-memory record-session save-to-wiki set-up-and-fix
npx skills add Hollum/little-brain-public
```

It worked if you see `Removed 4 skills` and then `Installed 1 skill`. The tool may also offer a skill
of its own, `find-skills`. Little Brain doesn't need it, so there you can answer No.

Do this in every project that has a copy. A copy stays old until you do. Your agent may offer to
update it, but don't wait for that.

**3. Start a new session with your agent,** and ask: "Which version of the Little Brain server is
running, and which version of the skill are you using?" You should hear 0.4.2 or newer, and
version 2. If the server is older, go back to step 1. If the skill is older, or your agent says it has
no version number, go back to step 2. Hearing version 2 doesn't mean that every old copy is gone: the
lists in step 2 show that.

Claude Code may ask before it loads the skill from the server. Without your yes it isn't loaded, and
your agent may answer without it and not tell you. A copy of your own doesn't depend on that:
install one with `npx skills add Hollum/little-brain-public`.

On a Mac, make a short recording before your next meeting. macOS may ask about the microphone
again.

Each release's archive carries `THIRD-PARTY-NOTICES.txt`, the licences of the software the program
includes.
