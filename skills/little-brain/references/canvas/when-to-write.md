# When to write, and how a correction lands

Read this before you start following a live Recording, and when you are unsure whether to write now or wait. The aim: the board is a few seconds behind and right, not ahead and wrong, and it does not jump under a reader's eyes.

## Let an exchange settle

A sentence is rarely the unit. A proposal is answered, qualified, sometimes withdrawn in the next breath. So after a read of the transcript, hold what is new until the exchange has settled: the speaker has finished, someone has answered, or the talk has moved on.

- **Ordinary items wait and travel together.** A new proposal, a question, a detail: gather them for about 15 to 30 seconds after they were said, then send what still stands in one `edit_canvas` where they belong together. That span is a starting point; a quick stand-up wants less, a slow discussion more.
- **What ends your read has had no answer yet.** A proposal or a question among the last lines you read waits for your next read, even when you write other things now: the reply may refuse it, change it or take it up.
- **A change of topic goes at once**: *now* rewritten, and a look at the headline and the picture: is the headline still the point, and does the picture still answer the meeting's question? Fix the headline then, in the same edit. People look up to find out where the meeting is. What the new topic brings still waits for its exchange: *now* may say *Mei suggests a second oven* before a line or the picture does.
- **An explicit decision goes at once**, as soon as its acceptance is in a numbered line ([what-was-said.md](what-was-said.md), *Decided*). People look up to check exactly this. The same write closes what led to it: an option in the picture takes its fate, a line about it under *Still open* moves to *Decided*, *now* says it, and the line *Nothing decided yet* goes, so the board never says two things ([edits.md](edits.md), *The first decision*).
- **A correction goes at once, and before anything new.** A wrong owner, a changed date, a decision reopened: fix what the board says first, then add.
- **Most reads end with no write.** Small talk, the room's housekeeping (the lights, a late arrival, an umbrella, a cough), a repeat of what the board holds, someone mid-thought, a line you are unsure of: change nothing.
- **Look again at what you held.** A proposal you left out a minute ago may have been taken up since.

The limit is 60 writes a minute for your client; a good canvas makes a few a minute at most.

## A change of mind updates the same line

When the group changes a decision, narrows it or makes an exception to it, or a task changes owner or date:

1. Edit **the same line, or the same option in the picture**, keeping its `id`. Its words become what holds now, and the time in its `title` becomes the time of the line that changed it.
2. Keep **what it replaced inside it**, in a `details` marked `superseded` with its own time in a `title` ([edits.md](edits.md), *A change of mind*). A person who remembers the old version finds it there.
3. Carry over every condition that nobody lifted. *"Internal staff only, after sign-off"* that replaces *"all customers, after sign-off"* still says *after sign-off*.
4. Say what happened in `description`: *Changes the opening plan to cold bread*.

While a change is being discussed but not accepted, the decision stays as it is and gains a clause: *"Being reconsidered: Mei wants May."* Do not add a second line for the same thing.

A slip of the tongue corrected in the next breath (*"sorry, 120, not 90"*) is not a change of mind: replace the value, and keep no `details`. An owner the transcript gave to the wrong Speaker, which a later line corrects, is the same kind of slip: replace the owner in place, and say who corrected it only if the lines show who.

When the person tells you a part is wrong, that is a correction from the best source there is. Fix that part at once, in place, and say in `description` that the person corrected it.

## The picture waits for the question

Place the picture when you can say the meeting's question in a word (canvas.md, *The board*, and [diagrams.md](diagrams.md)): often within the first minutes, later in a talk that wanders before it settles. Until then the headline and *now* carry the board, and the frame fills as things are decided and taken. A picture placed too early, on a guess at the question, is one you will want to replace, and a replaced picture loses the reader.

## Nothing moves

A reader finds a thing where they last saw it. The rule, with what may move, is canvas.md's *Stays in place*. While you follow a meeting it means: append at an anchor ([edits.md](edits.md), *Append a line*), change a status or a figure in place, and move a line to another list only in the call whose kept line moved it.

## Say what the canvas does not cover

The `title` of *now* says honestly what the board rests on. A hover shows it; the face keeps its one line.

- **A late start**: *"Follows the meeting from 12:40."* If you were asked in the middle, do not rebuild the earlier part from memory of a summary; read the transcript from the start if the person wants it covered, else say where the board begins.
- **A gap**: `read_transcript`'s first line names stretches *not heard yet* (`· not heard yet: 31:10–32:05`), and a read may say *not followed here*. A gap is the one thing of this kind on the face, since a reader must not trust a board that misses a minute: write it as soon as a read names it, as a clause at the end of *now* (*A minute is not heard yet.*), its times in that clause's `title` ([edits.md](edits.md), *A gap not heard yet*). Take it away when a later read has filled it and you have read those lines.
- **Sound with no words**: when the read's last line says why no words come (the model loading, sound with no speech), add nothing and leave the board as it is. A gap that the same read names still gets its clause.
- **Doubtful Speakers**: when voices are not told apart, say so once in the `title` of *now*, and name nobody on the face by a guess.

## Reading pace

Call `read_transcript` with the `recordingId` and `wait` (up to 55 seconds). It waits for what was said before the call to be heard, not for future speech. About every 10 seconds while people talk, slower in silence. Use `fromSeconds` to read on from where you were, a little before your last line, since the newest lines may have changed.
