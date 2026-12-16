# Share a transcript by link

Use `transcript_share` only for the person's own request. Check `action: list` for an existing or pending share of the intended subject before starting or retrying. A Temporary transcript can be shared only by the person from its view or overlay.

For `start`, supply one of `recordingId`, `audioFile` or transcript `path`. Omit the subject only when the person means whatever records now. Explain that anyone with the link can watch and that a visible Canvas and its referenced photos can be included.

- `waiting-for-person` means nothing has been shared yet. Direct the person to the confirmation on their transcript page. Only they press Share. Check with `list` for the outcome when needed.
- Report the observed state and where the link appears (`shownIn`). The person sends it. Never request, retrieve, log or forward the link.
- On refusal, decline or expiry, stop and explain. After an uncertain result, reconcile with `list` before doing anything else. Never bypass offline mode or confirmation.

For `stop`, `lock` or `remove`, identify the share by `share` from the list. Removal also needs the watcher number in `watcher`. Use `all` only for an explicit request covering every affected share. Only the person can unlock on their panel. Stopping a share leaves capture running.
