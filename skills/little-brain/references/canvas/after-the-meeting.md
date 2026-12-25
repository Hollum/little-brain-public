# After the meeting, and a canvas for a finished transcript

Read this when the Recording you followed has ended, or when the person asks for a canvas of a transcript that was never followed live. The order of work and the rules for who, words, names and status are in [live-session.md](../recording/live-session.md), *Finish the Canvas*. Read them first. This page has the smaller points.

## What changed when the Recording ended

While it recorded you read lines that were a few seconds old, some with no number and no Speaker. Afterwards the transcript is its kept runs: numbered lines, Speakers told apart, and a name where a Voice profile was recognised or the person named someone. Times may have shifted by a second or two, and `Speaker 2` may now be *Mei*. Some words are heard better and some worse, and a line can stand under the wrong voice.

Wait until it is transcribed: `read_transcript`'s first line says how far (`transcribed to`), and `get_status` says what is under way. Then read it whole by `recordingId` (or `audioFile`), in parts where the first line says a next part begins.

## Check the board against it

It is one pass, after you have read the kept run to its end. For a part you would change, find the numbered line that says otherwise. Without one, leave it. The two exceptions are *Status* and *What never happened* below. A board with nothing to fix is then a good result.

- **Names.** For owners, see *Who* in [live-session.md](../recording/live-session.md). A name in a `title` may follow the transcript's. On a board made from a finished transcript, [what-was-said.md](what-was-said.md) says which names may stand.
- **Dates and figures.** Compare each with its kept line. A weekday stays a weekday unless someone said the date.
- **Negations.** *"We will not ship Friday"* heard live as *"we will ship Friday"* is the costliest mishearing there is. Read each decision's line again, word by word.
- **Conditions.** Every *only if*, *unless*, *for now* that the line holds is beside its claim, in the same line.
- **Status.** Each `decided` has its acceptance in a line, each `committed` has someone taking the task in words, and each `done` has a line saying it was done. Lower any that has none, in the kept run or in a numbered line you read live ([what-was-said.md](what-was-said.md)), and any word that reads stronger than the kept line's own words: a suggestion shown as decided becomes *To suggest*, a hope shown as planned becomes *Hoped for, not arranged*, and the headline drops to its true strength with them (canvas.md, *The board*).
- **Doubtful words.** The line *May be misheard* holds what the two hearings leave doubtful, at most three, each with its alternative. Take an item out only when something other than the kept spelling settles it.
- **Time.** A `title` that gives a time gives the kept line's time, as that read prints it.
- **What is missing.** A decision or a taken task that the live board never caught is added now, at its list's anchor.
- **What never happened.** A claim with no trace in either hearing becomes a question under *Still open*, keeping its `id`, whatever its status was: *Does the gate close at nine? Not found in the transcript*. As *proposed* it would still say that somebody proposed it. A mark in the picture says so in its label, in place. Tell the person.
- **The picture.** Each number as its line says it, each arrow one that someone said, the scale still true; a sum or a gap nobody said still marked in plain words as our own count, and counted only from figures and dates that were said; what only the photo shows still marked as the photo's.
- **Notes not said in the meeting.** Check each finding against its named source and the final topic. Remove invalidated findings and keep your deductions labelled.

Then tidy once: the headline says where the main question ended at its real strength (a decision with its condition, a suggestion to someone who decides, or *Nothing decided* with what is still argued), and never states our own worry; a question that a kept line answered and the live board already moved stays under *Decided* as *Answered*; one the live board missed changes in place, its word *Answered* and the answer beside it; one that was put off stays under *Still open*, as it is or *Parked*. *Now* says how the meeting ended (*Opening on 1 April if the permit comes. The head baker is still open.*), and its `title` gains what was compared with the finished transcript and what was not, after what already stands there.

Do not reword a line that is right. Rewording gained readers little, and each change after the meeting is one more thing the person has to look at again.

**Fix in place; move nothing** (canvas.md, *Stays in place*). The person has seen the board while it grew, and a part that jumps, merges into another or goes away after the meeting reads as a change of substance. So keep every part under its `id` and in its place: rewrite its words, lower its status, add its condition. A task that was done stays, marked done. A repeat is taken out of the words that repeat it (*now*, a caption), not by deleting or merging parts. Do not move a part after the meeting, but for a line whose status you lower or raise, which goes to its new list or group keeping its `id`, and do not redraw the picture: correct its marks and labels in place.

Send the fixes as a few `edit_canvas` calls, each with a `description` that says what it corrects. Tell the person, in the conversation, each thing that changed in substance: a decision lowered, an owner changed, a date corrected. Do not leave them to find it.

## A transcript that was never followed

The same steps make a canvas from nothing:

1. `read_canvas` first. A canvas that exists is built on, and replaced only if the person asks.
2. Read the whole transcript before writing anything, then [investigate useful gaps](../discovery/investigate.md). With the end known, you can write each part in its final state at once: a proposal that was later decided is one `decided` line, and its option in the picture says *Decided*, with what it replaced inside it only where the group changed its mind on something it had settled.
3. One `set_canvas` with the board ([notes.md](notes.md)) already filled, its picture in its slot ([diagrams.md](diagrams.md)), but for the notes not said in the meeting; then the check above as a second pass over your own work. Add verified findings by edit after checking the audience.
4. Call `transcript_view` only if the person wants to look at it.

*Now* on such a canvas says how the meeting ended, and its `title` says it was made from the finished transcript.

## Handing over to the wiki

A canvas is no source. If the person asks to file the meeting, or [the session filing rule](../recording/live-session.md) makes this session the writer, follow [save.md](../memory/save.md) and cite the transcript's lines, never the canvas. The checked board tells you what to look for there, and nothing more. A Temporary transcript's canvas is used now and kept nowhere.
