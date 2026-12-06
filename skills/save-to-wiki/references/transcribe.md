# Transcribe existing audio

Resolve the supplied Audio file or path. Use a supplied run path directly when the task concerns its existing transcript.

For an imported Audio file, locate it through `list_audio_files` and follow pagination. For a Recording, use `list_recordings`. Preserve the source identity when reading its runs.

For a new file, inspect the available import tool's schema. Establish whether its path belongs to the client or server. If transfer is unavailable, report that limit rather than assuming the server can read a client path.

Import within the requested scope. After an uncertain result, inspect the Audio file catalog before retrying. Report waiting, failed, and completed transcription separately. Retry transcription only within the user's requested scope.

Read the kept result with `read_transcript`, including continuation parts. If wiki filing is requested, read [filing.md](filing.md) and follow this skill's write rules. A requested summary is read-only work: answer it from the kept result, or with Little Brain's `ask-memory` skill when it is installed.

Report the Audio file identity and observed result. An import can trigger an existing automatic ingester; this procedure does not start an additional writer.
