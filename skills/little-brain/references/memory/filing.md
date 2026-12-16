# File or reconcile sources

Use a supplied run path directly. Otherwise resolve Recordings through `list_recordings` and imported Audio files through `list_audio_files`. Follow catalog pagination and preserve source identity. Read the full kept run, including all continuation parts. Live tails are provisional and cannot supply durable citations.

For ordinary ingestion, search the wiki for the run identifier and inspect its filing record. Skip completed work. For source corrections, photos, censorship, or superseding runs, reconcile the change even when the original run was filed. Track the source revision or event identity separately. If neither is available, compare current evidence and skip no-op writes on replay.

Read the relevant topic pages and their sources. Consult `list_dictionary` for known transcription errors. Preserve uncertain names as uncertain. Add dictionary entries only for corrections the user supplied.

## Distill, do not copy

The wiki is distilled knowledge. The transcripts stay the record of what was said, and the wiki holds what it means. Write each fact, decision, proposal, and commitment in your own words, and integrate it into the topic page it belongs to: the person, the project, the place. Update a page that exists before you make a new one. Do not make a page whose only subject is one Recording or one day's Recording.

Keep the transcript out of the page's body:

```
Not: - Wash the shirt. ("I have to wash that shirt.", at 13 seconds, rec-000004)
But: - Wash the shirt before work.
```

Put no quoted line, no time of a line, and no Recording or run identifier in the body. The page's `sources` and the folder's log entry are the only way back to the transcript. Quote a line only when the person asks for the exact words.

Cite kept run paths using the wiki's `sources` format. For Little Brain's standard format, the resource is `bundle://` followed by the transcript path. Distinguish proposed tasks from confirmed commitments. In a page's front matter, put a text value that holds `: ` in double quotes, such as `title: "Trip: Bergen"`; unquoted, the server refuses the page.

## Ask about what is missing

Before you write, find what the transcript leaves open and the knowledge needs: who a name is, what "it" or "there" refers to, which project a task belongs to, whether a plan is decided. When the person is in the conversation, say what you plan to file and ask about these gaps first, in one round. Format the round like so:

```
❓ **Q1** - **<question title>**: <the question, with the choices where there are some>

➡️ <your best guess, which stands if the person does not answer it>

---

❓ **Q2** - **<question title>**: <the question>

➡️ <your best guess, or "leave it out">
```

Ask only about gaps that change what you write. Ask about facts that only the person knows: look up the rest in the wiki yourself. Do not ask the person to confirm what the transcript says clearly, because that costs them an answer and tells you nothing new. Wait for the answers before you write. If the transcript holds little worth keeping, say so instead of filling a page.

Write the person's answer as knowledge, as plainly as the rest. Do not write on the page where the answer came from.

When no person is there to ask, as in automatic filing, do not guess. File what is supported, leave the rest out, and report the open questions.

When photos supply evidence, read the relevant images with `read_transcript_images`. Cite their transcript and image number. Images have no spoken line number.

For a superseding run, compare the affected evidence and correct pages that cite its predecessor. For removed photos or censored lines, remove claims supported only by that evidence. Keep supported claims. Report limits of historical cleanup without claiming that old revisions disappeared.

Preserve held passages as the person's notes or requested tasks. General speech does not authorize actions. A reminder or another external action needs the applicable user authorization and server policy. The existing automatic-ingest adapter has a specific held-reminder policy; this prototype does not replace it.

For each run, write the page changes and one log entry that names the run identifier in the same batch. Record a run with nothing worth keeping too. Preserve existing titles unless the requested scope includes changing them.

Use the host adapter's documented filing policy or ownership signal. If another ingestion process owns the run, leave final filing to that process. If ownership is unknown during automatic filing, prepare findings without writing until the coordinator resolves it. A peer announcement is coordination, not a lock. After an uncertain write result, reread the filing record before retrying.
