# Diagnose the setup

Start with the failed operation and the error the person saw. If the evidence points to a specific stage, verify it there. For an unexplained failure or a full setup check, work through the stages in order. Stop at the first failure that explains the symptom and report the evidence and next step. A request for an explanation ends there.

Each check only reads. Do not restart, clear, reinstall or change anything during the check, because a change removes the evidence of the cause. Change things only after the check, as settings.md says.

## 1. The computer

The computer decides which model size fits ([models.md](models.md)). If you have a shell, read:

- The processor: `uname -sm`.
- The memory: `sysctl -n hw.memsize` on a Mac, or `/proc/meminfo` on Linux.
- On a Mac, the graphics chips and their memory: `system_profiler SPDisplaysDataType`.

A transcript with words that nobody said, or in the wrong script, can come from the graphics chip, not the model. The Speed log records whether a run used it (`gpu`). Report it with the computer's graphics chips.

## 2. The program

- Is it installed? `command -v memory-server`, else look in `~/.local/bin`. If it is missing, read [install.md](install.md).
- Which version? `memory-server --version`.

## 3. The server

`memory-server status` says whether a server runs, its address, where the memory is kept, and whether a Transcription model is installed. It changes nothing. Its exit code:

- 0: a server runs.
- 3: nothing runs. A client starts it when it connects.
- 4: a program holds the memory and serves nothing. Another program, for example the software with a window, can hold it.

## 4. The connection

- In Claude Code, `claude mcp get memory` says whether the connection is saved and whether it connects.
- If it says `Rejected`, the person did not approve the server of the project's `.mcp.json` when Claude Code asked. A rejected server is not loaded, and `/mcp` does not list it. Give the person the command that asks again: `claude mcp reset-project-choices` (in Claude Code, after `!` in the prompt). Then they restart and choose to use the server. Only the person approves a server: do not change `enabledMcpjsonServers` or `disabledMcpjsonServers` in the settings yourself, because an agent that approves its own tools goes around the person, and Claude Code blocks it.
- `memory-server clients` lists each client name with its access.
- If the connection is saved but the tools are missing, the client did not load them. A client loads its tools only when it starts. The first start of the server can take longer than the client waits. If the server runs now, one restart of the client usually connects it.

From here on, the Little Brain tools give the rest. If they do not work, stop here and report the stage.

## 5. The memory and the Recorder

Read `get_status` and `get_recorder_status`. They say where the memory is, whether the Recorder is reached, and the sync status.

### A project's notes as files

If a project keeps its notes as files, `get_status` lists each copy in `wikiCopies`, with its `folder` (in the wiki), its `to` (on this computer) and its `state`:

- `current`: the files are the wiki's folder as it stands here.
- `behind`: a round is owed or under way. It ends by itself. If it does not, a server may not run, because only a running program keeps a copy current: read `memory-server status`.
- `missing`: the folder is gone, is no folder, or holds no marker that reads, or another memory's. The server writes nothing there and does not make it again. Tell the person; they turn the copy off, or off and on again to make it anew. A folder that comes back with its marker, for example a branch checked out again, is followed again.
- `failed`: the last round stopped. `reason` names the file.

`keptAside` lists the files that someone changed by hand and the server set aside, as `page (edited).md` next to the page. The server does not read or change them. The person reads one, has the agent move what matters into the wiki, and deletes it. `notOurs` names a `.gitignore` or `.gitattributes` that is the person's own: more than the pages can be committed then. `notice` says it in a sentence.

A project agent that is told a page does not exist, or that is refused a write with `OUTSIDE_HOLD` or a tool with `HELD_CREDENTIAL`, is held to its folder. It reads and writes the wiki only there, and still reads every transcript. This is not a fault. Only the person lifts a hold: they revoke the connection and issue another. Do not widen it yourself.

## 6. Recording

Read the microphone state that the server reports. If the system permission is missing, the person must allow it for the program that started the server.

## 7. Transcription

Read `list_settings` and `list_local_models`. Look at the selected model, its language, whether it is installed, and the transcriptions that `get_status` says are under way. A Recording that waits for a model, or for a server that does not answer, waits with a reason. Give the person that reason.

## 8. Filing in the wiki

If automatic filing is on, look for the filed result of a transcript separately from the transcript. A transcript that arrived does not prove that it was filed.

## The log and the crash reports

Read these when a stage fails and its status does not say why:

- The server's log: `memory-server logs --level warning --since 1h`. Add `--json` to read it with `jq`. The log holds none of the person's words.
- On a Mac, the crash reports: the files that begin with `memory-server` in `~/Library/Logs/DiagnosticReports`. A crash report says which part of the program stopped it. A crash during a transcription is often a model that is too big for the computer ([models.md](models.md)).

Do not clear the log. It is the evidence that the person or a developer needs later.

## A Diagnostics package for the developers

`memory-server diagnostics export <folder>` writes one zip with the log, the build and the store's sizes, and on a Mac the crash reports. It holds no transcript, page, voice or key, and it is sent nowhere. Make one only when the person asks, or when they agree to give it to the developers.

## Report

Report each stage that you checked, in order: what you saw, and which stage failed first. Say which stages you did not check. Give the cause only when the evidence shows it. If the cause is a guess, say that it is a guess.
