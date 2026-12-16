# Set up Little Brain

Help the person get to a working connection. Then make sure that a recording becomes a transcript. Use the setup that already works. Ask only about choices that change the result for the person, because each question costs them time.

If a step fails and its answer does not say why, do the check in [diagnose.md](diagnose.md). Then come back to the step.

## Look first

Before your first question, find out what this computer already has. The person expects you to look, not to ask what you can see. Each check only reads: do not install, start, connect or pair anything during it.

If you have a shell, check these:

- **The server.** `command -v memory-server`, else `~/.local/bin/memory-server`. If it is there, `memory-server --version` and `memory-server status`. `status` says whether a server runs, where the memory is kept, whether that memory chose where it lives, and whether a Transcription model is installed.
- **A memory from before.** The folder that `status` names. If the server is not installed, look for its default folder: on a Mac `~/Library/Application Support/Memory-Server-Dev`, on Linux `~/.local/share/memory-server-dev`. A `known-recorders.json` in that folder means that this memory met a hardware Recorder before. Look only at the names of the files. Do not read what the memory holds.
- **The software with a window.** `/Applications/Little Brain.app`, and its memory, `~/Library/Application Support/LittleBrain`. Do not open that folder's files, and do not point the server at it: the server refuses it.
- **A Recorder on the cable.** `ls /dev/cu.usbmodem*` on a Mac, `ls /dev/ttyACM*` on Linux. Only list the names; do not open a device. A name there can be another USB device, so say "maybe a Recorder" until the server confirms it.
- **The connection.** In Claude Code, `claude mcp get memory`. Also look for a `.mcp.json` in this project that names `memory-server`.
- **The computer.** The processor, the memory and, on a Mac, the graphics chips, as [diagnose.md](diagnose.md) step 1 says. You need them for the model size.

If the Little Brain tools already work, also read `get_status`, `get_recorder_status` and `list_local_models`. With owner access, read `recorder_access` with `action` `read`: `recorders` lists each Recorder that the server can reach now, by cable or by air (a new one is not set up yet), and `known` lists each Recorder that this memory met before. Without the tools, you cannot see a Recorder by air. Say so; do not guess.

Then tell the person what you found in a few short lines, in their words: what is installed, whether a memory exists, whether a Recorder was found or was met before, and whether an agent is connected. Then recommend the next step from what you found, and ask only about what stays open. For example:

| What you found | Recommend |
|---|---|
| Nothing installed, no Recorder on the cable | A simple setup: the memory on this computer, recording with its microphone |
| Nothing installed, maybe a Recorder on the cable | Install the server, then set up the Recorder and keep the memory on it |
| The server is installed, with a memory, and no agent is connected | Connect this agent to that memory. Do not make a new one |
| A memory that met a Recorder before | Connect to that memory, then reach its Recorder again |
| The software with a window holds a memory | Ask whether the person wants this agent to use it. Do not make a second memory in its place |
| Everything works | Say so, and offer a short test or the list of what the person can do |

Do not open with a menu of everything that the skill can do. If the person asked for the setup, and the state shows what is missing, start with that.

## Find out what the person wants

Ask as settings.md says, with the question tool when you have one. First get each answer from the request and from the state. Ask only about what stays open.

### Simple or advanced

For a first setup, ask first whether the person wants a simple or an advanced setup. Recommend simple. If the request already says how much the person wants to choose, do not ask.

A simple setup asks only for the languages and, where the server offers it, whether this computer stays offline, as “Choose whether this computer stays offline” says. It uses these choices:

- Install the MCP server.
- Save the connection for all the person's projects.
- Make a new memory on this computer, for the person alone, as one memory for all their projects. A request that asks for a project's own notes is an advanced choice: ask as “Where the memory belongs” says.
- Record with this computer's microphone.
- Give you owner access. The person must still run one command, as “Choose the access” says.
- Install the recommended model for the person's languages, in the size that fits this computer ([models.md](models.md)).
- Keep the audio of a recording for the time that the server ships, which the summary at the end says.
- Let the session that records file its recordings, as “Choose how recordings are filed” says, and make no test recording. Offer the test and the other ways of filing in the list at the end.

A simple setup does not fit every case. If a memory exists on this computer, if the person has a hardware Recorder, or if they join another computer's memory or a team, ask only the questions for that part. If the request does not say so, do not ask about a team or a hardware Recorder during a simple setup. Offer them in the list at the end.

At the end of a simple setup, tell the person each choice that you made, and say that they can change each one later. The person did not see these choices, so the summary is where they learn them.

### Advanced setup

An advanced setup asks each question at the step that needs it. These are typical questions:

- What to install: the MCP server, the software with a window, or both.
- Where the recordings and notes are kept: on this computer, or in a memory that already exists.
- Where the memory belongs: on the Recorder, on this computer, or for this project only. Ask it with the question about where the connection is saved, as “Where the memory belongs” says.
- Which access to give you: owner, editor or reader.
- Where the agent's connection is saved: for all the person's projects, or in a `.mcp.json` file of this project.
- What records: this computer's microphone, or a hardware Recorder.
- Who uses the memory: the person alone, or a team.
- Which languages the person speaks, which models to install, and which size of each ([models.md](models.md)).
- How long the audio of a recording is kept after it became text: from 0 to 168 hours. Read the current value and its limits from the server's settings. While the audio is kept, the person can transcribe a recording again. With 0 hours, the audio goes at once and this is not possible. The text stays in each case.
- Whether this computer stays offline, so that it never shares a transcript by link.
- Whether to make a short test recording.
- How recordings are filed in the notes.

These are examples. Ask about other choices in the same way.

Use the person's words. Say “this computer's microphone”, not “the built-in Recorder”. Say “where your recordings and notes are kept”, not “store root” or “main storage”. If the person's needs do not require a change, keep the technical defaults.

### Where the memory belongs

Ask this in the same call of the question tool as the question about where the connection is saved (“Save the connection”), as the first of the two questions. Do not ask it when the request shows the choice, for example “set this up for this project only”.

Ask: “Where do your recordings and notes belong?” Give these choices, in this order:

- “On your Recorder”: your recordings and notes are kept on the Recorder, and each computer that you connect to it reaches the same memory. Offer it only when a hardware Recorder is plugged in or known: `recorder_access` with `action` `read` lists it in `recorders` (`carrier` `cable` or `air`) or in `known`. If the Little Brain tools do not work yet, you cannot read this: do not offer it. The Recorder can be set up later, as “Make sure that it is the right memory” says. Recommend this choice when it is offered.
- “On this computer”: one memory for all your projects, kept on this computer. Everything that you record and file is in one place. Recommend this choice when there is no Recorder.
- “This project only”: your notes for this project are files in a folder of the project, and this project's agent reads and writes only those notes. It still reads every transcript and recording. Say what this costs: the memory is still one, kept where your recordings and notes are kept, and the folder is a copy that the server keeps current, one way. A change that you make to a file by hand is kept aside and is not merged. The folder comes with a `.gitignore`, so that only the pages can be committed. Transcripts and recordings are never files in the project.

What follows from the two answers:

| Where the memory belongs | Where the connection is saved | Command |
|---|---|---|
| On your Recorder, or on this computer | For all projects | `connect`, and the `claude mcp add --scope user` line |
| On your Recorder, or on this computer | In this project's `.mcp.json` | `connect`, and the stdio entry |
| This project only | Either: the project's own connection is made, since only it is held to the folder | `connect --project <path>`, as “Set up a project's notes” says |

A team's wiki in a Git repository is not available yet. Do not offer it. If the person asks for it, say so.

### Set up a project's notes

Do this for “This project only”. `<path>` is the project's folder.

1. Ask whether this project's agent may write (editor, the default) or only read (reader). The project's connection never has owner access. Keep the connection that you have for the rest of the setup.
2. Run `memory-server connect --project <path>`, with `--profile reader` for a reader, and with `--store-root` where you use one. Keep the folder and the names that it chooses unless the request names others. The notes go to the folder `<path>/wiki`, from the wiki folder `wiki/projects/<the project's name>`, and the connection is named `project-<that name>`.
   The server must have run once on this memory: a new memory that no `serve` has started is refused `NOT_CONNECTED`, and nothing is issued. Start the server once, then run the command again. Name the project by its real path: on a Mac a path through `/tmp` or `/var` is a link, and the copy refuses it.
3. It does two things and says how to take each back: it gives this name a connection held to that wiki folder, and it turns on the copy. Then it prints the project's connection, with no secret. It writes no `.mcp.json`: add the `memory` entry to the project's file, and keep its other servers, or run the `claude mcp add --scope project` line that it prints. Write the command as `memory-server`, as “Save the connection” says.
4. If it refuses, read what it says: it names the command to run next. A name that is allowed already and is not held is not changed. Revoking it is a separate act that the person must agree to, or you give `--name` another name.
5. Read `get_status`. In `wikiCopies`, the copy of the project's wiki folder has `state` `current`, or `behind` for a short time. The pages appear in the folder within a few seconds while a server runs, and else when one starts. Tell the person to restart the client, because it loads its tools when it starts.

## Connect the agent

If the Little Brain tools already work, use the connection that exists. If they do not work, find the installed server and read its help. Use the connection instructions of the installed version, because they can change between versions.

If `memory-server` is not installed, read [install.md](install.md). Then come back here.

### Choose the access

Ask the person which access to give you, with the question tool. For “This project only”, the project's connection is editor or reader, as “Set up a project's notes” says. Give these choices, each with what it can do in plain words:

- Owner: everything the person can do. This includes the setup: a model other than the default, the language, automatic wiki filing, and a hardware Recorder.
- Editor: read and write the notes, read the transcripts, and start and stop recordings. No setup.
- Reader: read the notes and the transcripts only.

Put the recommended choice first. The recommendation depends on whose memory it is:

- A new memory on this computer: the person makes it, so they are its owner. Recommend owner. After the setup, keep the access that the person chose.
- A memory on another computer that the person joins: recommend editor. The owner of that memory does the owner operations on the main computer.
- A memory that exists on this computer: recommend the access that the client has. If one operation needs owner access, ask again at that step. When the operation is done, give the person the command that lowers it again.

If the person picks editor or reader, run `connect` with that `--profile`. If the person picks owner, give them the command to run: `memory-server connect --profile owner`, with the client name and store root that you use. In Claude Code, the person can type it after `!` in the prompt. Only the person gives owner access. Do not run that command yourself, and do not raise your own access. An agent that widens its own permission loses the person's trust. Tell the person that `connect --profile editor` lowers the access later.

Each change of access disconnects the running client until it restarts. Tell the person this, so that the restart does not look like a fault. If the person chooses the access before the first restart, no more restart is necessary.

### Save the connection

`connect` gives a named client access to a store root. If the request does not need another store root or client name, keep the ones that exist, so that the access that the person gave stays valid.

`connect` then prints the connection in more than one form. Ask the person where to save it, in the same call as “Where the memory belongs”. Recommend no choice unless the request shows one: each choice is good for a different person. For Claude Code, these are the choices:

- For all the person's projects: the `claude mcp add --scope user` line that `connect` prints first. The connection works in each folder where the person starts Claude Code.
- For this project only, in a `.mcp.json` file in the project's folder: the stdio entry under “Other ways to connect”. The person can commit the file, so that the team gets the same connection. Claude Code asks each person to approve the server of a project file at the next start. Say this in the choice, because it is one more step.

If the `.mcp.json` file is shared, write the command as `memory-server`, not as the full path that `connect` prints. The full path holds this computer's user name, and it is wrong on another computer. Do not put a secret in a `.mcp.json` file, because the file can be committed. If a `.mcp.json` file exists, add the entry to it, and keep the other servers in it.

For another client, give the person only the line or the entry for that client.

When the person gave permission for the setup and you have a shell, run the connection command. If you have no shell, give the person the exact command for their computer. Apply the printed configuration in the way that the client supports. Keep secrets out of the chat and out of files that you make.

For a memory on another computer, use the paired helper and its pairing procedure. A loopback address (127.0.0.1) points to this computer, not to the other one. Do not make the server public to get a connection, because then each person on the network can reach the memory.

This step is done when the client lists the Little Brain tools and a status read succeeds. A saved configuration alone does not prove a connection.

### Until the client restarts

A client loads its tools only when it starts. After `connect` and a saved connection, this session still has no Little Brain tools, whatever access `connect` gave. Do not say that you have access, that you are connected, or that you can use the memory. Say what is true: the client is allowed, the connection is saved, and the tools arrive after the restart. For example: “You allowed me as owner and the connection is saved. I can use your memory after you restart Claude Code.”

Ask for one restart only. Before you ask, do and test all that you can yourself. The person restarts; they do not test. If you have a shell:

1. Start the server that the setup needs. When `memory-server status` says that nothing runs, no client is served, so start it yourself and do not ask the person. For a Recorder on the cable, the server needs hardware access, and a server that the client starts has none. Recommend `memory-server start-at-login on --hardware` (version 0.3.0 and later; `memory-server --help` lists `start-at-login`). It starts the server with hardware access now and at each login, so the Recorder is reached again after the computer restarts, and the client's bridge starts it in place of a server of its own. It adds a program that starts at each login, so run it only after the person says yes. It refuses while a server that it did not start runs: stop that server first with `memory-server stop`. `memory-server start-at-login off` removes it. If the person says no, or the server is older, start it for this session only: `nohup memory-server serve --hardware > /dev/null 2>&1 &`, and tell the person that it does not start again after the computer restarts. On a Mac, macOS can ask the person once to allow Bluetooth for the program that started it. The client's bridge finds this server when the client restarts.
2. Install the Transcription model with `memory-server setup`, after the person agreed to its size.
3. Test the connection through the bridge that the client will start. Send it JSON-RPC lines on standard input, and keep the input open until the answers arrive:

   ```sh
   { printf '%s\n' \
     '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"setup-check","version":"1"}}}' \
     '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
     '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_status","arguments":{"description":"setup check"}}}' \
     '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"recorder_access","arguments":{"action":"read","description":"setup check"}}}'
     sleep 20; } | memory-server mcp
   ```

   Read the answers as you would read the tools' answers: where the memory is, whether a model is ready, and, with owner access, whether a Recorder is on the cable. Call other tools in the same way when the setup needs them. Report what failed, and fix it before the restart.

Then the person restarts once. For a connection in the project's `.mcp.json`, tell them before the restart that Claude Code asks whether to use the `memory` server from this project, and that they choose to use it. Another answer is saved, and the server is not loaded again.

In the new session, read `get_status` first, to confirm that the tools arrived. If the tools are missing, read `claude mcp get memory` and do as [diagnose.md](diagnose.md) step 4 says.

## Make sure that it is the right memory

Read `get_status` and `get_recorder_status`. If the tools are available, also read `main_storage` in read mode and `list_devices`.

For a memory that exists, make sure that it is the right one before you change the setup. To join a memory, to choose new storage, to move the memory, and to replace lost storage are four different operations. Do only the operation that the person's choice needs, because the wrong one can hide or replace their memory.

For a new installation, use the setup tools and the next steps that their answers give. If the tools need owner access, tell the person how to give it. To admit a hardware Recorder, use the secure password or the physical step that the server names.

A hardware Recorder can be plugged in while the server does not show it. Then the server can have no access to the cable or the radio. For example, a server that a client started has no such access. Read the server's status and its help to find how to start it with hardware access. When no server runs, start it yourself with hardware access, as “Until the client restarts” says. When a server runs, a restart of it ends the session of every client. Then ask the person before you restart it, and stop it with `memory-server stop` before you start it with hardware access. `memory-server start-at-login status` says whether the server already starts with hardware access at each login. Tell the person each physical step when it is due: plug in the cable, push the button, type the password into the program.

This step is done when you know the memory and the source that records, and both can be reached. If pairing or admission is not complete, say so clearly.

## Prepare transcription

A recording becomes text only when a Transcription model is installed. `status` says whether a model is installed. If no model is installed, choose the models with the person before the first recording, as [models.md](models.md) says. Then the person does not find out from a recording that never becomes text.

For this computer's microphone, read the microphone state that the server reports. If the system permission is missing, tell the person which program needs it. A remote server uses the microphone and the permissions of its own computer.

Recording what this computer plays, such as the other people in a call, is a second permission on a Mac: Screen & System Audio Recording. It is given to the program that started the server, such as the terminal. The system gives no way to ask about it in advance. So `computerSound.state` in `get_recorder_status` reads `notAsked` until the first start with `source` `computer` or `both`, and that start shows the system's question on the person's screen. `notAsked` is normal and needs no fix. A setup request alone does not start such a recording; offer it as a test only when the person wants to record calls or videos.

A refused permission may give silence rather than an error. When a recording of the computer's sound gets no lines while something plays, `computerSound.note` says so. The person then opens System Settings > Privacy & Security > Screen & System Audio Recording, allows the program that started the server, and starts the recording again. `computerSound.state` `none` means that this program cannot record the computer's sound on this computer, for example off a Mac. A headset that is one device for sound and microphone may also read `none`; this is not yet seen on a Mac. Where the memory is kept on another Recorder, `computerSound` is absent and a start with `source` is refused. In each case, offer the microphone, or `import_audio_file` for a recording the person already has.

For a team, tell the person who shares the memory. Apply the team setting that they asked for, and give them the server's recording notice. A shared memory does not give each person a private space.

This step is done when the model is ready and the source that records reports no open problem. An installed model does not prove that transcription works.

## Choose whether this computer stays offline

Do this step only if `list_settings` lists `offline`. If it does not, skip this step: this server cannot share a transcript yet. Also skip it if the request already gives the answer, or if `offline` reads `changed`, because then the person chose it before.

Offline means one thing: this computer never shares a transcript by link, so it never connects to Little Brain's share server, through which a person far away watches a live transcript that the person shares. It does not stop Remote models, a transcription server or Claude Code. Do not tell the person that nothing leaves the computer.

Ask one time: “Should this computer stay offline? Then it never shares a transcript by link, and nobody far away can watch your live transcript. Everything else works the same.” Give these choices:

- “No”: nothing is shared until you share a transcript yourself. Recommend this choice, because it is how the server ships and it sends nothing by itself.
- “Yes, stay offline”: you cannot share a live transcript with someone far away until you turn it off.

If the answer differs from the value that `list_settings` reads, run `change_setting` with `name` `offline` and `value` `true` for “Yes” or `false` for “No”, and give the person its `notice`. Else change nothing.

`change_setting` needs owner access. If you do not have it, do not raise your access. Ask the person to give it for this step, as “Choose the access” says, and give them the command that lowers it again after. Or the person changes it in the Settings of the software with a window.

This step is done when `list_settings` reads the value that the person chose. Later, a share that is refused `OFFLINE` means that this computer is set to offline. Turn it off only when the person asks.

## Make a short test

Before you record audio, tell the person about the short test and ask whether to make it. Use a test recording that the person agreed to, or an audio file that they give. A general setup request does not give permission to record with the microphone.

For a test recording, start it once. Stop it while you are still active, because no timer stops it after you end. After an uncertain answer, read the capture state before you try again. A second start can make a second recording.

Read the transcript that is kept. Make sure that words you can recognize arrived. Report each problem separately: missing speech, the wrong language, or a slow transcription. Read the sync status. A transcript on this computer is not the same as a receipt from the Recorder.

If the person does not want a test, report “Connected; capture and transcription not tested.” Do not call that state fully verified.

A test recording stays in the memory as each recording does. The keep time removes only its audio, and its text stays. No tool deletes a recording, so tell the person this if they ask to remove the test.

## Choose how recordings are filed

Filing means that the useful content of a recording goes into the person's notes without a request for each one. Ask the person how they want it. Give these choices:

- In the session that records. When the person asks an agent to record, that agent files the recording, as [live-session.md](../recording/live-session.md) says. This needs no setup. A recording that no agent started, for example one made with the button, is filed only when the person asks.
- In the background, for every recording. The server starts a separate Claude Code session for each new transcript. This needs a setup and a sign-in, and it runs on the person's own plan with that provider.
- Only when the person asks.

Recommend the first choice. If the person is not sure, use the first choice, because it starts nothing new.

Only one of them files a recording, because two writers file each transcript twice:

- For the first choice, leave the background filing off. Change nothing else.
- For the background, read the filing setup that exists and its supported provider. Tell the person the cost before you turn it on. Then make sure that a filed result arrived, separately from the transcription. Do not promise background filing for every agent.
- For filing only on request, leave the background filing off. Add one line to the wiki's instructions page, `wiki/agents.md`, through [save.md](../memory/save.md): “File a recording only when the person asks.” The agent that records reads this page, so the choice stays after this session ends.

## Finish

Give a short result of the setup in plain words:

- What is connected.
- Where the recordings and notes are kept: on the Recorder, on this computer for all projects, or, for this project only, the folder of the project that holds the notes.
- For this project only: the folder's name, and that its `.gitignore` lets only the pages be committed. Say that a change to a file by hand is kept aside and not merged, that the agent of the project reads and writes only these notes and still reads every transcript, and that a committed page is out of the memory's reach. A simple setup says that the memory is on this computer, for all projects.
- What records.
- Which model transcribes, and in which size.
- Whether speech becomes text.
- The result of the test.
- How long the audio of a recording is kept.
- How recordings are filed.
- Whether this computer is offline, where the server offers it.
- The steps that stay open.

Say which access you have. If you have owner access, name the command that lowers it.

### Usage reports

Usage reports are off until the person turns them on. Ask the person one time, at the end of a setup, whether they want to send them. Read `usageReports` in `list_settings` first. Ask only when its `value` is `false` and its `notice` says that only the person turns them on. Any other `notice` means that this program cannot send, so do not ask. Do not ask again when the person said no before.

Say what is sent before you ask, in plain words: once an hour, how many times agents called each tool, how each call ended and how long it took. Never what the person says, records or writes. Their IP address reaches the stats server, which keeps only the country. Give two choices, “Yes, send usage reports” and “No, keep them off”, and recommend neither. It is the person's choice.

If the person says yes, tell them to type `memory-server usage on` in a terminal window themselves. You cannot turn reports on: `change_setting` refuses it, and the command works only when a person types it. Do not run it yourself, in a pseudo-terminal or by writing `settings.json`, because the person's own act is their consent. `memory-server usage status` shows what is sent and where. If the person says no, change nothing.

The person can turn reports off at any time. When they ask, turn them off yourself with `memory-server usage off`, or with `change_setting` if you have owner access.

### What the person can do next

End with one list, in the form that settings.md gives. What it holds depends on where the setup is:

- While setup steps stay open, the list holds those steps. These can fit: check if it works, file every recording in the background, connect a hardware Recorder, share the memory with a team, and add another computer, and give a project its own notes folder.
- When no step stays open, or when the person says that they are finished, the list holds what the person can do with Little Brain. The person has a product that they did not use yet, and “the setup is done” does not tell them what it does. If a setup step still stays open, name it in one line before the list.

For example, after a finished setup:

```
1. 🎙️ Record a meeting
2. ⏹️ Stop a recording
3. 📝 Get live notes
4. 🔎 Ask your memory
5. 📥 Save to your notes
6. 🎧 Transcribe a file
```

Offer only actions the connected tools support. Keep voice names, locations, and advanced settings for when they become useful.

When the person picks one, use the corresponding Little Brain procedure. End with one example that the person can use the next time, such as:

```
Try “/little-brain stop” to stop the recording.
```

Write the example in the form that the person's client starts a skill with. Include the server prefix if the host shows one. In a client that has no such form, give the words to say.
