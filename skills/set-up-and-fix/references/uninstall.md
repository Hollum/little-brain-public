# Uninstall

Remove what the person asks to remove, in the order below. The order matters: a running server holds its files, and the credential can be revoked only while the program is still installed.

## Ask what to remove

Ask with the question tool, as one question where the person can pick more than one. Recommend the first three:

- The program, `memory-server`.
- The agent's connection to it, and its access.
- The skills in this project.
- A project's notes folder: only its connection and its copy are turned off. Its files stay.
- The memory: the recordings, the transcripts, the wiki, the voices and the downloaded models.

The memory is a separate choice, because its removal cannot be undone. Without it, a later install finds the memory again.

## Before you remove the memory

Run `memory-server status` to find where the memory is kept. If it is kept only on this computer, its removal erases each recording, transcript and wiki page for good. If a hardware Recorder keeps it, the Recorder still has it, and only this computer's copy goes.

Tell the person what goes, with the folder and its size (`du -sh <folder>`). Then ask again, as a separate question, with “Keep the memory” as the recommended choice. Remove it only after a second yes, because one wrong answer must not erase a person's memory.

The memory of `memory-server` is in `~/Library/Application Support/Memory-Server-Dev` on a Mac, and in `$XDG_DATA_HOME/memory-server-dev` (else `~/.local/share/memory-server-dev`) on Linux, unless it was started with `--store-root`. Never remove `~/Library/Application Support/LittleBrain`, nor the one kept before the rename, `~/Library/Application Support/PocketMemo`. Those folders belong to the software with a window, not to this server.

## Remove, in this order

1. If a project keeps its notes as files, turn the copy off while the server still runs, because a tool does it. With owner access, read `list_settings`, then call `change_setting` for `wikiCopies` with the whole list but the project's entry. The files stay where they are: the pages, the files kept aside, `.gitignore`, `.gitattributes` and `.wiki-copy/`. Tell the person the folder, and that the files no longer change. Remove them only if the person asks, as a separate request, because they are the person's project. Removing the memory leaves them too.
2. Stop the server: `memory-server stop`. The installer refuses to remove a running program. If a client started the server, the client can start it again, so close the client's Little Brain connection first or stop it after step 4.
3. Revoke the access: `memory-server clients` lists the names, and `memory-server revoke <name>` revokes each one. The default name is `mcp-bridge`. A project's connection is named `project-` and its folder, unless the person gave another name; its revoke ends its hold. A revoked credential cannot be used again, even if a copy of it remains.
4. Remove the connection from the client. For Claude Code, `claude mcp remove memory --scope user` removes the connection for all projects. If the connection is in a project's `.mcp.json`, remove only the `memory` entry (a project's connection is always there), and keep the other servers in the file.
5. If the background ingest was set up (`memory-server claude-code setup`), remove its Claude Code plugin, `recorder-memory`, with Claude Code's plugin commands. Its settings are Claude Code's, so the program's removal does not remove them.
6. Remove the program:

   ```sh
   curl -fsSL https://github.com/Hollum/little-brain-public/releases/latest/download/install.sh | bash -s -- --uninstall
   ```

7. If the person chose it and said yes twice, remove the memory's folder.
8. Remove the skills last, because you use this skill until the end: `npx skills remove record-session ask-memory set-up-and-fix save-to-wiki`, from the project's folder.

## Make sure that it is gone

- `command -v memory-server` finds nothing.
- `claude mcp get memory` finds no connection.
- The memory's folder is gone, or it is still there if the person kept it.

Report what you removed and what stays. If the memory stays, tell the person where it is, and that a new install finds it again. Tell the person to restart the client, because a running client keeps its tools until it restarts.
