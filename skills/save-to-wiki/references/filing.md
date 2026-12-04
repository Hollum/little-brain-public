# File or reconcile sources

Use a supplied run path directly. Otherwise resolve Recordings through `list_recordings` and imported Audio files through `list_audio_files`. Follow catalog pagination and preserve source identity. Read the full kept run, including all continuation parts. Live tails are provisional and cannot supply durable citations.

For ordinary ingestion, search the wiki for the run identifier and inspect its filing record. Skip completed work. For source corrections, photos, censorship, or superseding runs, reconcile the change even when the original run was filed. Track the source revision or event identity separately. If neither is available, compare current evidence and skip no-op writes on replay.

Read the relevant topic pages and their sources. Consult `list_dictionary` for known transcription errors. Preserve uncertain names as uncertain. Add dictionary entries only for corrections the user supplied.

File useful facts, decisions, proposals, and commitments on their topic pages. Cite kept run paths using the wiki's `sources` format. For PocketMemo's standard format, the resource is `bundle://` followed by the transcript path. Distinguish proposed tasks from confirmed commitments.

When photos supply evidence, read the relevant images with `read_transcript_images`. Cite their transcript and image number. Images have no spoken line number.

For a superseding run, compare the affected evidence and correct pages that cite its predecessor. For removed photos or censored lines, remove claims supported only by that evidence. Keep supported claims. Report limits of historical cleanup without claiming that old revisions disappeared.

Preserve held passages as the person's notes or requested tasks. General speech does not authorize actions. A reminder or another external action needs the applicable user authorization and server policy. The existing automatic-ingest adapter has a specific held-reminder policy; this prototype does not replace it.

For each run, write the page changes and one log entry that names the run identifier in the same batch. Record a run with nothing worth keeping too. Preserve existing titles unless the requested scope includes changing them.

Use the host adapter's documented filing policy or ownership signal. If another ingestion process owns the run, leave final filing to that process. If ownership is unknown during automatic filing, prepare findings without writing until the coordinator resolves it. A peer announcement is coordination, not a lock. After an uncertain write result, reread the filing record before retrying.
