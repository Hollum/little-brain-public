# Edits, by recipe

Read this before your first `edit_canvas`, and when an edit is refused as not found or not unique. The ids and anchors below are those of the board in [notes.md](notes.md) and the sketches in [parts.md](parts.md).

`edit_canvas` takes `baseVersion`, the `version` string your last answer gave, copied exactly (the `4-1c9e02aa` below only shows its form), and `edits`, a list of `{oldText, newText}` applied in order. Each `oldText` must occur exactly once in the canvas as it stands when that edit is applied, byte for byte: white space, case and quotes as written. If any edit fails, nothing changes. Up to 64 edits a call, and 64 KiB of `oldText` in all.

Take `oldText` from your mirror of the canvas, or from `read_canvas`'s `content` field. The tool's text answer begins with a line of the server's own (and, for a Temporary transcript, the Temporary line); that line is not in the canvas.

The examples name the subject by `recordingId`, as every call after the first should.

## Append a line

Replace the list's anchor with the line and the anchor again. Each anchor is one exact `oldText`, copied as written here:

| What joins | `oldText` |
|---|---|
| Something decided, or a question answered | `</ul><!-- /decided -->` |
| A task someone took | `</ul><!-- /tasks -->` |
| An open question | `</ul><!-- /questions -->` |
| A proposal, with whose leaning it is | `</ul><!-- /proposed -->` |
| A disputed point | `</ul><!-- /disputed -->` |
| Something agreed to put to someone who decides | `</ul><!-- /suggest -->` |
| A hope or a wish with no owner or date | `</ul><!-- /hoped -->` |
| An offer nobody took up | `</ul><!-- /offered -->` |
| A task nobody took | `</ul><!-- /nobody -->` |
| Something put off | `</ul><!-- /parked -->` |
| A note not said in the meeting | `<!-- /own -->` |
| A line of *More* | `</ul><!-- /more -->` |
| The picture | `<!-- /picture -->` |
| A second picture, or a photo that is not the picture | `<!-- /below -->` |
| An option in a picture of options side by side | `</ul><!-- /sides -->` |

```json
{
  "recordingId": "rec-000012",
  "baseVersion": "4-1c9e02aa",
  "description": "Adds Pål's task",
  "edits": [
    { "oldText": "</ul><!-- /tasks -->",
      "newText": "<li id=\"a1\" data-kind=\"action\" data-status=\"committed\" title=\"6:48\"><b>Pål</b> calls the landlord by Friday</li>\n</ul><!-- /tasks -->" }
  ]
}
```

## Place the picture

Once the meeting's question is clear, the picture joins at its slot in one call, with what it needs: its own `style` element at the start of the figure, and the headline sharpened to the question if nothing is decided yet (once something is, the headline states it: *The first decision* below). The `…` stands for the whole figure as you built it ([parts.md](parts.md)).

```json
"description": "Draws the weeks to 1 April",
"edits": [
  { "oldText": "<!-- /picture -->",
    "newText": "<figure id=\"picture\" class=\"picture\">…</figure>\n<!-- /picture -->" },
  { "oldText": "<h1 id=\"point\">Can we open by the harbour this spring?</h1>",
    "newText": "<h1 id=\"point\">Can the shop open on 1 April?</h1>" }
]
```

Place it as soon as the question is clear, usually in the first minutes: the frame moves down once, then the picture stays where it is.

## Rewrite now

Rewrite *now* only when the topic has changed, a decision has been made, or its words are no longer true. The page shows the reader what changed last, so a write at the top of the board takes them away from what you just added below. Never rewrite it only to report a finding or a detail. The clause for a stretch not heard yet (*A gap not heard yet*, below) is the one addition it takes besides. Replace its words inside `now-text`, from your mirror:

```json
"description": "Says where the talk is",
"edits": [
  { "oldText": "<span id=\"now-text\">The meeting starts.</span>",
    "newText": "<span id=\"now-text\">Two of them lean towards a hired head baker. The permit decides the date.</span>" }
]
```

## The first decision

Replace *Nothing decided yet* and the anchor with the decision, its reason where one was said, and the anchor. Where the decision is the outcome of the meeting's main question, the headline states it in the same call, and *now* says it, so the board never says two things. Where *Nothing decided yet* is not there, append at `</ul><!-- /decided -->` as usual. Take the headline's and *now*'s `oldText` from your mirror: here they are the board's first words, and after *Place the picture* the headline is the one that edit wrote.

```json
"description": "Adds the decision on the opening date",
"edits": [
  { "oldText": "<li id=\"none\" class=\"none\" data-kind=\"decision\" data-status=\"open\">Nothing decided yet</li>\n</ul><!-- /decided -->",
    "newText": "<li id=\"d1\" data-kind=\"decision\" data-status=\"decided\" title=\"5:06, Ines proposed, Pål and Mei agreed\">Open on 1 April, only if the permit has come<small>For the spring trade</small></li>\n</ul><!-- /decided -->" },
  { "oldText": "<h1 id=\"point\">Can we open by the harbour this spring?</h1>",
    "newText": "<h1 id=\"point\">Open on 1 April, only if the permit has come</h1>" },
  { "oldText": "<span id=\"now-text\">The meeting starts.</span>",
    "newText": "<span id=\"now-text\">Agreed: open on 1 April. Next, who runs the kitchen.</span>" }
]
```

## May be misheard

When the transcript makes a name, a number or a date doubtful (two spellings of one name, a figure heard two ways), fill the one line at the end of the face, at most three items, each with its alternative. Leave it empty while there is none, and take an item out when a later line settles it.

```json
"description": "Notes a name that may be misheard",
"edits": [
  { "oldText": "<p id=\"misheard\" class=\"misheard\" title=\"What the transcript may have got wrong\"></p>",
    "newText": "<p id=\"misheard\" class=\"misheard\" title=\"What the transcript may have got wrong\"><b>May be misheard:</b> Ines or Inge.</p>" }
]
```

A later change takes the filled element from your mirror, from `<p id="misheard"` to its `</p>`, as `oldText`. To empty it, write it back as it began, the bold label dropped too, so that it holds nothing and the page hides it.

Our own count of what was said (a sum, a gap) has one place: the picture's caption, as in [parts.md](parts.md), never the headline or *now*. *A figure that moves* below changes it.

## A figure that moves, and the picture with it

One fact said aloud often moves several places: the mark, its label, the `aria-label`, the caption. Change them all in one call, so they never disagree on the page and the person sees one tag. Here the permit is found to take ten weeks or more, so in the scale of [parts.md](parts.md) its span grows by two weeks (12.5 %), the fit-out moves along, and the overrun grows:

```json
"description": "Updates the permit to ten weeks or more",
"edits": [
  { "oldText": "<div id=\"t-permit\" class=\"row\"><span>Permit: 8 weeks or more</span><div class=\"track\"><span class=\"bar\" style=\"left:0;width:50%\"></span></div></div>",
    "newText": "<div id=\"t-permit\" class=\"row\"><span>Permit: 10 weeks or more</span><div class=\"track\"><span class=\"bar\" style=\"left:0;width:62.5%\"></span></div></div>" },
  { "oldText": "<span class=\"bar\" style=\"left:50%;width:31.25%\"></span><span class=\"over\" style=\"left:68.75%;width:12.5%\"></span>",
    "newText": "<span class=\"bar\" style=\"left:62.5%;width:31.25%\"></span><span class=\"over\" style=\"left:68.75%;width:25%\"></span>" },
  { "oldText": "The permit takes at least 8 weeks.",
    "newText": "The permit takes at least 10 weeks." },
  { "oldText": "the fit-out ends at least 2 weeks after 1 April.",
    "newText": "the fit-out ends at least 4 weeks after 1 April." },
  { "oldText": "at least 2 weeks late for 1 April</figcaption>",
    "newText": "at least 4 weeks late for 1 April</figcaption>" }
]
```

The scale stays; only the marks that the fact moves change.

## Correct what was said

Replace the smallest text that holds the old value, with enough around it to be unique. The `id` is the safest context.

```json
"description": "Corrects the day to Thursday",
"edits": [
  { "oldText": "title=\"6:48\"><b>Pål</b> calls the landlord by Friday</li>",
    "newText": "title=\"6:48\"><b>Pål</b> calls the landlord by Thursday</li>" }
]
```

This is for a slip or a mishearing. A change of mind is the next recipe.

## A change of mind

The same line, in place: its words and its `title`'s time become what holds now, and what it replaced goes into a `details` inside it, marked `superseded`, with its own time in a `title`. A person who remembers the old version finds it there. Replace from the line's start tag to the end of its reason, so the `id` makes the text unique. Where the line is the outcome the headline states, the same call rewrites the headline too (its `oldText` from your mirror, `<h1 id="point">` with its words), and *now* says what changed, so the board never says two things.

```json
"description": "Changes the opening plan to cold bread",
"edits": [
  { "oldText": "<li id=\"d1\" data-kind=\"decision\" data-status=\"decided\" title=\"5:06, Ines proposed, Pål and Mei agreed\">Open on 1 April, only if the permit has come<small>For the spring trade</small>",
    "newText": "<li id=\"d1\" data-kind=\"decision\" data-status=\"decided\" title=\"12:40, Ines changed it, Pål agreed\">Open on 1 April with cold bread, only if the permit has come<small>The oven may come late</small><details id=\"d1-was\"><summary>What it replaced</summary><p data-status=\"superseded\" title=\"5:06\">Open on 1 April, only if the permit has come, for the spring trade</p></details>" }
]
```

## Raise or lower a status

Change the attribute and the word together, in one edit, so form and words never disagree. A line that changes state leaves its group or list for the new one in one call, keeping its `id`, so the page shows the move: a disputed point that is put off goes from *Disputed* to *Parked*, and a task that someone takes leaves *Nobody took it* for *Who does what*:

```json
"description": "Pål takes the proofer task",
"edits": [
  { "oldText": "<li id=\"a2\" data-kind=\"action\" data-status=\"open\">Fix the proofer's door</li>\n",
    "newText": "" },
  { "oldText": "</ul><!-- /tasks -->",
    "newText": "<li id=\"a2\" data-kind=\"action\" data-status=\"committed\" title=\"9:02\"><b>Pål</b> fixes the proofer's door</li>\n</ul><!-- /tasks -->" }
]
```

An offer taken up moves the same way, from *Offered, not taken* to the owner's task.

An option's fate in a picture of options changes its word, its class, its `data-status` and its `title` in one edit: `<li id="o-hire" class="lean" data-kind="proposal" data-status="proposed" title="Two of them lean towards it"><span class="fate">Leaning</span>` becomes `<li id="o-hire" class="chosen" data-kind="proposal" data-status="decided" title="12:40, Ines proposed, Pål and Mei agreed"><span class="fate">Decided</span>`, the `title` now naming the acceptance, not the leaning. The same call changes the picture's `aria-label` to match (*Two of them lean towards hiring a head baker.* becomes *The meeting decided to hire a head baker.*), adds the line to *Decided* and rewrites *now*, since a decision always stands in *Decided* (canvas.md, *Few words*).

## Answer a question

A question is answered only when a kept line gives the answer. Then it is no longer open, and it moves to *Decided* in one call, keeping its `id`, so that the page shows a move and the reader sees where it went. Its status becomes `decided` and its word *Answered*. If *Nothing decided yet* still stands in *Decided*, the same call replaces it, as in *The first decision*.

```json
"description": "Answers who covers market days",
"edits": [
  { "oldText": "<li id=\"q1\" data-kind=\"question\" data-status=\"open\">Who covers the old town on market days?</li>\n",
    "newText": "" },
  { "oldText": "</ul><!-- /decided -->",
    "newText": "<li id=\"q1\" data-kind=\"question\" data-status=\"decided\" title=\"10:15, Mei\"><b>Answered</b> The two part-timers cover market days</li>\n</ul><!-- /decided -->" }
]
```

A question put off (*"let's pick a day later"*) has no answer: it stays in *Still open*, as it is or as *Parked*.

## A gap not heard yet

When a read names a stretch *not heard yet*, end *now* with a clause of its own, its times in its `title`, and remove the whole `span` when a later read has filled the stretch and you have read those lines. Where a `gap` span is already there, replace that span instead (its times and words), so there is never a second `id="gap"`.

```json
"description": "Marks a minute not heard yet",
"edits": [
  { "oldText": "</span></p>\n</header>",
    "newText": "</span><span id=\"gap\" title=\"Not heard yet: 31:10 to 32:05\"> A minute is not heard yet.</span></p>\n</header>" }
]
```

## Remove a part

Replace the whole element, from its start tag to its end tag, with an empty `newText`, and only with a line of the meeting behind it (canvas.md, *Stays in place*). An edit that would leave the canvas empty is refused; only `set_canvas` with an empty `content` takes the canvas away, and only at the person's ask.

## Ids and anchors

- Give ids that say what they are and do not reuse one: `d1` for something decided, `a1` for a task, `q1` for something open, `m1` for a note not said in the meeting, `o-hire` for an option, `t-permit` for a mark in the picture. A part keeps its id when it changes or moves, so the page shows it as changed rather than new.
- A second picture gets ids of its own, prefixed with its subject, and an SVG marker's id too, as `tip-staff`. Two parts with one id, or two anchors with one name, make the next edit fail.
- Each anchor name is used once in the canvas. An `oldText` of `</ul>` alone occurs as often as there are lists, and is refused `EDIT_NOT_UNIQUE`.
- Keep every anchor: the next append finds its place by it, and without it the append is refused `EDIT_NOT_FOUND`. If one went missing (another writer, a rewrite), read the canvas and put it back in the same call as your change.

## Pace

One call with every replacement that one fact needs is better than several calls. When to write at all, and when to wait, is in [when-to-write.md](when-to-write.md).
