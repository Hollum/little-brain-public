# After the meeting, and a canvas for a finished transcript

Read this when the Recording you followed has ended, or when the person asks for a canvas of a transcript that was never followed live. The two are the same work: the finished transcript is better evidence than the live one, so the board is checked against it once, part by part.

## What changed when the Recording ended

While it recorded you read lines that were a few seconds old, some with no number and no Speaker. Afterwards the transcript is its kept runs: numbered lines, Speakers told apart, and a name where a Voice profile was recognised or the person named someone. Times may have shifted by a second or two, words may have been heard better, and `Speaker 2` may now be *Mei*.

Wait until it is transcribed: `read_transcript`'s first line says how far (`transcribed to`), and `get_status` says what is under way. Then read it whole by `recordingId` (or `audioFile`), in parts where the first line says a next part begins.

## Check the board against it

This check raises a status only where a kept line holds the acceptance, answer or yes the live board missed, in place; never on a hunch, and it never merges a weaker line into a stronger one.

Go through every line of the frame, the headline, *now* and every mark and label of the picture. For each, find the transcript line that holds it and check:

- **Names.** An owner or a name in a `title` that was a `Speaker` number takes the name the transcript now gives. A name you wrote is the one the line gives. Still unnamed stays unnamed.
- **Dates and figures.** As the kept line says them. A weekday stays a weekday unless someone said the date.
- **Negations.** *"We will not ship Friday"* heard live as *"we will ship Friday"* is the costliest mishearing there is. Read each decision's line again, word by word.
- **Conditions.** Every *only if*, *unless*, *for now* that the line holds is beside its claim, in the same line.
- **Status.** Each `decided` has its acceptance in a line; each `committed` has its owner saying yes; each `done` has a line saying it was done. Lower any that does not ([what-was-said.md](what-was-said.md)), and any word that reads stronger than the kept line's own words: a suggestion shown as decided becomes *To suggest*, a hope shown as planned becomes *Hoped for, not arranged*, and the headline drops to its true strength with them (canvas.md, *The board*).
- **Doubtful words.** The line *May be misheard* holds only what the finished transcript still makes doubtful, at most three, each with its alternative, and goes where none is left.
- **Time.** A `title` that gives a time gives the kept line's time, as that read prints it.
- **What is missing.** A decision or a taken task that the live board never caught is added now, at its list's anchor.
- **What never happened.** A part with no line behind it is the one thing removed after the meeting, because a false claim costs more than a change the reader sees. Tell the person you removed it.
- **The picture.** Each number as its line says it, each arrow one that someone said, the scale still true; a sum or a gap nobody said still marked in plain words as our own count, and counted only from figures and dates that were said; what only the photo shows still marked as the photo's.
- **Notes not said in the meeting.** Check each finding against its named source and the final topic. Remove invalidated findings and keep your deductions labelled.

Then tidy once: the headline says where the main question ended at its real strength (a decision with its condition, a suggestion to someone who decides, or *Nothing decided* with what is still argued), and never states our own worry; a question that a kept line answered and the live board already moved stays under *Decided* as *Answered*; one the live board missed changes in place, its word *Answered* and the answer beside it; one that was put off stays under *Still open*, as it is or *Parked*. *Now* says how the meeting ended (*Opening on 1 April if the permit comes. The head baker is still open.*), and its `title` says the board was checked against the finished transcript, or what could not be checked.

Last, **read it as the person will**: the first screen in a glance, then each line once, quickly. Rewrite a line that needs a second read in plainer words, and count the first screen's words against the budget (canvas.md, *Few words*). Then shorten a repeat (a fate the picture already shows, a decision *now* already names) and a caption that says in words what its picture already shows.

**Fix in place; move nothing** (canvas.md, *Stays in place*). The person has seen the board while it grew, and a part that jumps, merges into another or goes away after the meeting reads as a change of substance. So keep every part under its `id` and in its place: rewrite its words, lower its status, add its condition. A task that was done stays, marked done. A repeat is taken out of the words that repeat it (*now*, a caption), not by deleting or merging parts. Do not move a part after the meeting, but for a line whose status you lower, which goes to its weaker list or group keeping its `id`, and do not redraw the picture: correct its marks and labels in place.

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
