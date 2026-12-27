# Assist an ongoing session

## Establish the session

Work from what the person wants to have when the talk ends. They seldom know which features exist, so a goal is enough:

- **They want to follow along, or to know what was decided or what to do next.** Open the view, keep a [Canvas](../canvas/canvas.md) while people talk, and [check the open question](../discovery/investigate.md) whose answer would change their next step. The view shows only the words, and a listener cannot sort out from a running text what was decided, taken back or left open.
- **They name one output**, such as questions, wiki context or a dashboard. Make that one, in the form they ask for, and leave the others. A list can be a reply and needs no Canvas: give new items beside your next call, and the whole list at the end.

Say in one line at startup what you will keep, so that the person can say no. If you are to start capture, start it first, because people may already be talking. Then read [canvas.md](../canvas/canvas.md) before the first `set_canvas`.

Identify the Recorder, ongoing Recording, and whether this session started it. Track successor Recording identifiers when continuous capture rolls over. Resolve capture and assistance deadlines separately from the request. State the interpretation at startup. Use the timer established by the capture procedure for an explicit recording duration. If a shared Recording makes the interpretation consequential, clarify before scheduling its stop. State a finite monitoring window when none is given. Use host-supported cancellation and waits. A skill cannot promise background work after the host ends its execution.

For a call or a video, the capture source decides whose words arrive. The microphone hears the room. The computer's sound (`source` `computer`) hears the other people in the call. `both` holds the two in one Recording, and the Speaker model tells the voices apart by sound, not by source. Through the speakers the microphone hears the call too, so the other people are recorded twice and the transcript can be worse: suggest headphones, or `computer` alone when the person only listens. A headset that is one device for sound and microphone may be refused `NO_COMPUTER_SOUND`; this is not yet seen on a Mac. The source lasts until capture is stopped, also into the next Recording when continuous capture rolls over. A start while a Recording is under way changes nothing, and its answer's `source` says what records. To change the source, ask the person before stopping and starting again. Start the computer's sound only when the person asks for it, never because a call seems to begin.

If the person should see the words as they come, open one view with `transcript_view` as recording.md says, once at the start. The page updates itself: it is not a reason to read more often, and no read of yours goes into it.

Stay with the session. When your turn ends, the help ends, and the person does not see that nobody is reading. After the start, go on in the same turn, round after round, until capture stops, the person ends it, or the monitoring window is over. One round:

1. **Pause** about 10 seconds, longer during silence. Use the host's own wait, or `wait_for_transcription_events`: call it once with no `after`, which answers at once and gives a `seq`, then pass the last `seq` as `after` with a `wait` of about 10. The `wait` of `read_transcript` is no pause. It returns as soon as earlier words are heard, often within a second, so a session paced by it is used up in a minute.
2. **Read** on from a little before your last line, because the newest words can still change.
3. **Write** what has settled. Most rounds write nothing, and that is no reason to stop.
4. **Look up** a question the room left open, once, if a source you can reach answers it. Open the source itself, because a search hit is not yet an answer. Put the finding, with its source, where you keep the rest.

In most hosts a message with no tool call ends the turn. That includes the friendly one after the start that says you will keep following, and nothing follows it. So say what the person needs at startup (what records, what you keep, who files) in a line or two in the same message as your next call, and go on with the round. Report no progress: the Canvas is the report. What the person writes meanwhile reaches you between calls: answer it first, shortly, then go on. End the turn early only if the host wakes you by a timer or a background wait, and continue at each wake. With neither a host wait nor `wait_for_transcription_events` you cannot stay: do not loop, say at the start that you read only when asked, and offer to refresh. When the monitoring window closes first, say that you stopped reading and that capture goes on. Promise to read along only if you do.

Keep one reader and one coordinator. They can be the same agent. Use existing native workers when available. Otherwise perform bounded work sequentially and explain the resulting update pace.

## Read efficiently

Read with `read_transcript`, the Recording identifier, and a bounded `wait` within the schema's limit. `wait` catches up to audio observed at call time. It does not wait for future speech.

Follow the continuation position returned for a long response. Reread from the start of the unsaved region and replace its provisional view. A fixed overlap can miss earlier corrections. Compare text and speaker changes, not just the highest timestamp. Periodically reconcile kept runs. Read without a speaker filter to retain provisional lines.

`wait_for_transcription_events` also reports kept-run lifecycle and source-change events. Preserve its returned cursor and drain `more`. On `missed` or `begunAgain`, reconcile the Recording and run list. Deduplicate replayed work by source and operation. It is not a live-text subscription. A local event-file watcher requires an existing host adapter and the correct local store. A remote MCP connection supplies no filesystem access.

Show stale or incomplete coverage when the result says `behind this call` or `not followed here`. An empty read is not proof that the meeting ended.

Under `computer` or `both`, the computer's sound delivers nothing while nothing plays, and the Recording holds silence there. An empty read then can mean a quiet call, or a system that does not let the program record the computer's sound. Read `computerSound` in `get_recorder_status`: `lastSoundAt` says when sound last came, and `note` says what the person can do. The note shows for about the first second of every start, so read again a few seconds later before relaying it. Say it once, not on every read.

## Dispatch bounded work

For live research, follow [the investigation procedure](../discovery/investigate.md). Batch meaningful new material. Start a worker only for an independent question or artifact that merits its cost.

| Worker | Input | Result |
|---|---|---|
| Wiki lookup | Topic or unresolved question, source window | Relevant prior knowledge with citations |
| Web research | Public question within authorized scope | Answer, URLs, date, uncertainty |
| Dashboard | Current session state and revision | Updated requested local artifact |

Give each task a session identifier, task identifier, input revision, evidence references, allowed output, and completion condition. Request a compact result. Merge results only if their source revision still applies. Cancel or replace obsolete tasks.

Keep one task active per role initially. Coalesce new input while it runs. Use a bounded queue. Limit research by unresolved questions rather than every noun spoken. Share summaries and relevant excerpts instead of the whole conversation.

For a dashboard, keep rendering separate from reasoning. Where it shows the transcript itself, draw that part as [transcript-page.md](transcript-page.md) says. Update a small state document and reuse the renderer when available. Mark provisional statements and show freshness. Keep output local unless publication is requested. Temporary content requires a verified nonpersistent display path, and `transcript_view` is one; otherwise provide only the current conversational answer.

## Finish or recover

When the person asks for a summary, or to stop, read once more first, and only then stop if they asked for it. From the stop until the run is kept, which can take half a minute, a read gives no words. So answer from what you have heard, marked as provisional, in the same message as the call that waits for the kept run: the person has the answer while you wait. Then read the kept run to its end and say only what it adds or corrects, since the last things said are often the next meeting and the tasks.

### Finish the Canvas

If you kept a Canvas, do these in order:

1. **Write what you heard and have not written**, before the kept run comes: the summing-up, the last tasks, *now*. It keeps the strength it had in the talk, and step 3 corrects what was misheard.
2. **Read the kept run to its end.** While `read_transcript` says that it is still being transcribed, wait within the session's remaining budget. If it does not come, say on the board and to the person that the check was not made.
3. **Compare the two, both ways.** The kept run is a second hearing of the same talk, and it can be wrong where the live words were right. So a part stays as it is unless a numbered line clearly says otherwise. Then add each decision and each taken task that a numbered line holds and the board lacks.
   - **Remove nothing because you did not find it.** What you cannot find in either hearing, after you have looked for it in other spellings, is lowered. A decision or a taken task without its yes takes the weaker word. A claim with no trace at all becomes a question under *Still open*, keeping its `id`, and says *not found in the transcript*. A mark in the picture says so in its label, in place. A yes you read live counts, also where the kept run lost it or gives it another label. Your own notes, counts marked as yours and what a photo shows stay as they are.
   - **Who.** A `Speaker` label says which voice the software heard, and it is sometimes wrong. A label alone never changes or removes an owner that stands on the board. If the kept label points to somebody else, keep the owner and show beside it, in words the reader sees, that the two hearings differ on who it was. Only the words of the talk change an owner (*"Mei, will you ring them?"*, *"Yes"*), or the person telling you.
   - **A task with no owner yet.** *"I'll book the bus"* names nobody, so its owner is whoever spoke the line. A name that the transcript gives as that line's Speaker may fill the place. A Speaker number may not, nor a role worked out from a number, unless the lines themselves tie the voice to a name ([what-was-said.md](../canvas/what-was-said.md)).
   - **An owner known by the voice alone**, new or already on the board, is shown as uncertain where the name stands: the reader sees it, and why, without pointing at anything. Where one doubt holds for several owners, one visible line beside them may say it for all, if the reader can tell which names it covers.
   - **Common words, figures, dates and every *not*.** Where the two hearings differ, take the kept one if the rest of the talk supports it. If nothing settles it, show both in *May be misheard*.
   - **The spelling of a name.** Keep the board's and show the other beside it in *May be misheard*. Only the person, in what they typed or told you, or a source outside the recording settles it.
4. **Claim only what you checked, and tell the person what changed.** Add to the `title` of *now*, after what stands there and in the meeting's language, what you compared and what you did not. Say it of the words and of who said them separately, and never call an owner checked who rests on the voice alone. In the conversation, name each change of substance: a decision lowered, an owner changed or filled in by the voice alone, a date corrected, a claim turned into a question.

[after-the-meeting.md](../canvas/after-the-meeting.md) has the smaller points, and how to make a Canvas from a finished transcript.

### Close the session

When capture ends, wait within the session's remaining budget for kept runs. Check notes outside the Canvas that rest on live lines against them. Report incomplete finalization if it remains pending.

A live dashboard is not the canonical wiki.

## File what was recorded

A Recording that this session started is this session's to file, unless another writer has it. Settle the writer at startup:

- Read `background_ingest` where your profile lists it. If its mode is `automatic`, the background ingester files every Recording: leave filing to it and do not race it.
- If `wiki/agents.md` says to file only when the person asks, do not file.
- If you cannot tell, ask the person once.
- Otherwise this session is the writer. Say so at startup, so that the person can say no.

Never file a Temporary transcript.

Follow [the wiki write rules](../memory/save.md) and [filing procedure](../memory/filing.md). While the Recording goes on, file only what a kept run already supports, such as a part that a bound closed, and only when it is worth keeping. A live tail is provisional and cannot be cited: hold what it suggests as candidates, and write none of it yet.

When capture ends and the runs are kept, look at the whole Recording before you write. A later line can correct an earlier one, so decide from the whole picture what to add, what to update, and what to remove, both among your candidates and on the pages that exist, including what you filed while it went on. Then write, and before you ask anything: the person was told at the start that this would be filed and may have walked away, so no question holds it up, the round in filing.md included. Say on the wiki page what nobody has settled, such as a task whose owner is not known, and write no guess as a fact. What somebody asked to keep back stays out of the wiki, since other people's assistants may read it: tell the person so by its time and not its content, and it goes in if they say so. When it is filed, ask once about what is missing, in the round in filing.md, and correct the page when the answer comes. Without an answer the page stands as it is.

On disconnect, mark the view stale and retry with backoff within the session's limit. After restart, resolve the Recording and kept runs again. Treat cursors as hints until the server confirms continuity.

At the stop condition, stop owned workers and report capture state, unresolved work, and artifact paths. Stop recording only when the user's instruction includes it. Preserve a minimal checkpoint only when persistence is permitted.

Keep source references for derived artifact items. On censorship, removal, or changed evidence, invalidate affected items and pending tasks. Reconcile the artifact before accepting late worker results. After assistance ends, saved copies receive no further updates unless a runtime explicitly maintains them.
