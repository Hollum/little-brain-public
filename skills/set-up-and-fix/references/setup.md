# Set up PocketMemo

Guide the person to a working connection and a verified recording-to-transcript path. Reuse working setup. Ask only for choices that affect their result.

## Establish what they want

Resolve these choices from the request and available state:

- Whether this computer keeps the memory or connects to an existing memory.
- Whether recording uses this computer's microphone or a hardware Recorder.
- Whether the memory is personal or shared with a team.
- Which language they speak and whether they want automatic wiki filing.

Ask about unresolved choices at the step that needs them, one at a time, in the person's words. Say “this computer's microphone”, not “the built-in Recorder”. Say “where your recordings and notes are kept”, not “store root” or “main storage”. Keep technical defaults unless the person's needs require a change.

## Connect the agent

If PocketMemo tools already work, continue with the existing connection. Otherwise locate the installed server and inspect its help. Use the installed version's connection instructions.

If no `pocketmemo-server` is on the PATH or in `~/.local/bin`, it is not installed. Tell the person, and give them the install command for a terminal, on macOS 14.2 or later or Linux on x86_64:

```sh
curl -fsSL https://github.com/Hollum/little-brain-public/releases/latest/download/install.sh | bash
```

It installs for this user only, with no administrator rights, and says how to add `~/.local/bin` to the PATH when that is needed. Run it yourself only when the person asks you to. After the install, continue with `setup` and `connect` below.

For an installed `pocketmemo-server`, `connect` prints one line to paste for each client it knows and grants access for a named client on a store root. Give the person that one line for their client, not every variant it prints. The default new grant is `editor`. Keep the existing store root and client identity unless the request requires another.

A recording becomes text only once a Transcription model is installed. The person can install it without giving you more access: `pocketmemo-server setup` in a terminal says the size and asks before it downloads, and `status` says whether a model is installed. Offer that first when no model is installed, so that the person does not learn it from a recording that never becomes text. Owner access permits the other setup operations, such as admitting this computer to a hardware Recorder, and installing a model through you. Say early when the setup needs it. The person grants it, by the command `connect` names, and restarts the client. Do not raise your own access, and do not run the grant for yourself: an agent that widens its own permission loses the person's trust. When the setup is done, give the person the command that lowers the access again. Say that each change of access cuts the running client off until it is restarted, so that the restart does not look like a fault.

Within authorized setup, run the supported connection command when shell access permits it. Otherwise give the person the exact command for their host. Apply the printed configuration through the client's supported mechanism. Keep secrets out of chat and generated files. Never treat a profile refusal as permission to widen access.

For a memory on another computer, use the supported paired helper and its pairing procedure. A local loopback address points to this computer, not the other one. Do not expose the server publicly as a connection shortcut.

Finish this step when the client lists PocketMemo tools and a status read succeeds. A saved configuration alone does not establish connectivity.

## Confirm the intended memory

Read `get_status` and `get_recorder_status`. When available, inspect `main_storage` in read mode and `list_devices`.

For an existing memory, confirm its identity before setup changes. Joining a memory, choosing new storage, moving memory, and replacing lost storage are different operations. Select only the operation needed for the person's stated choice.

For a new installation, use the available setup tools and their next-step responses. If the tools require owner access, report the supported grant route. For hardware admission, use the secure password or physical confirmation mechanism the server names.

A plugged-in hardware Recorder that the server does not report can mean that the server has no access to the cable or the radio. A server that a client started is one such case. Read the server's status and its help for how it is started with hardware access. Restarting the server ends every client's session, so ask the person to do it and say what to type. Tell the person each physical step when it is due: plug in the cable, press the button, type the password into the program.

Finish this step when the intended memory and capture source are identified and accessible. Report incomplete pairing or admission explicitly.

## Prepare transcription

Inspect `list_settings` and `list_local_models` when available. Check the selected transcription model, supported language, installation state, and any reported dependency.

If the selected model is missing, explain its download size and install it within the authorized setup scope. Inspect download status rather than starting duplicate downloads. Keep the user's existing model choice when it works for the requested language.

For a transcription server, use its supported configuration and secure key-entry mechanism. Explain where audio will be sent before choosing a remote service. Do not introduce a paid endpoint as an implicit default.

For a built-in Recorder, inspect the reported microphone state. If system permission is missing, tell the person which host program needs it. A remote server uses that computer's microphone and permissions.

For team use, explain who shares the memory. Apply the requested team setting and relay the server's recording notice. Shared memory does not imply private spaces for each participant.

Finish this step when the required model is ready and the capture source reports no unresolved blocker. Do not infer transcription success from installation alone.

## Verify with a short example

Explain the short test before capturing audio. Use an explicitly authorized test recording or an audio file the person supplies. A general setup request alone does not request microphone capture.

For a test recording, start once and arrange its stop while the agent remains active. Do not promise a timed stop without a reliable executor. After an uncertain response, inspect capture state before retrying.

Read the resulting kept transcript and verify that recognizable words arrived. Report missing speech, language problems, or delayed transcription separately. Check sync status and distinguish local completion from receipt by the Recorder.

Automatic wiki filing means that each new transcript's useful content is written into the person's notes without being asked. Offer it in those words. If the person wants it, inspect the existing ingestion setup and its supported provider. Say before enabling it that it runs in the background and uses the person's own plan with that provider. Leave it off when the person is unsure. Verify a filed result separately from transcription. Do not start a competing writer or promise background support for every agent.

If the person declines a test, report “Connected; capture and transcription not tested.” Do not describe that state as fully verified.

## Finish

Give a short setup result in plain words: what is connected, where the recordings and notes are kept, what records, whether speech becomes text, the test outcome, and outstanding steps. Name the command that lowers owner access again if it was raised.

Offer natural next requests: “Record this meeting”, “Transcribe this file”, or “What did we decide yesterday?” Keep optional voice naming, locations, and advanced settings for when they become useful.
