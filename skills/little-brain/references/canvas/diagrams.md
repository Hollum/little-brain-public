# Choosing the picture, and drawing it honestly

Read this when the meeting's question becomes clear. The board has one picture on its first screen (canvas.md, *The board*). It earns that place when a person who looks up for two seconds understands the key insight from its shape, and when it claims no more than was said.

## Start from the meeting's question

Every meeting works on a question, even when nobody says it as one. Ask what it is, in one word, then choose the form that answers that word. Choose for this meeting: the same question can take many shapes, and the shape that fits the meeting's own things (its rooms, its weeks, its people, its money) is the one people recognise.

| The question | What the picture shows | Make the insight show by |
|---|---|---|
| **When**, and will it be in time | The dates on a line **to scale**, today and the deadline marked | The span that does not fit, in the strong mark: the weeks a step takes against the weeks there are |
| **How much**, and does it fit | The amounts on **one scale from zero**, against the limit | The limit as a line, and the part past it in the strong mark |
| **Where** | A rough plan of the place, as the people know it | What goes where, and the place that is short, blocked or contested |
| **Why** | Causes in the order they act, each link with the verb that was said | The link that breaks, or the one cause that most of the others pass through |
| **Which** | The options side by side, on the points the meeting itself raised | Each option's fate in a word, and the point that decides between them |
| **Who** | The people or groups and what passes between them | A hand-off with nobody on it, or one person who carries too much |
| **How**, in what order | The steps on one line, a branch where a condition splits it | The step that is uncertain, drawn dashed, and what waits on it |
| **How big a part** | A whole split into its parts, or a row of units | The part that matters, against the whole |

A meeting that asks two questions has one that the other depends on: draw that one. A lecture has the idea that the rest leans on: draw its mechanism. A brainstorm's picture is the ideas grouped by what they are about, with nothing marked as chosen.

When nothing in the meeting has a shape (a plain list of updates), the picture is the one update that changes something, in large type with its figure, and the frame holds the rest. Do not draw boxes round words: a drawing that only frames text is no drawing.

## Build it in the plainest way

- **HTML and CSS first**: time lines and scales, bars, a row of days, options side by side, a set of rooms. The words stay at the type tokens' sizes at every width, and the picture can span the board's width on a laptop.
- **Inline SVG** only for shapes HTML draws badly: arrows between things, curves, a plan of a place.
- **The photo** when the people drew the answer themselves ([notes.md](notes.md), *The photo and its pins*).

[parts.md](parts.md) has two sketches in HTML.

**Size.** On a laptop the picture takes a real share of the first screen, a third to a half of its height and the board's full width where its content is wide (a time line, a row of days), so that it reads as the board's picture and not a figure in a corner. The frame still starts on the first screen.

**It never breaks a phone.** The board is about 300 px wide there, and one part wider than that pushes the whole board past the screen's edge:

- **Places and widths in per cent** of the picture (a bar's `left` and `width`, a date's mark), never in pixels that add up past 300.
- **Grid tracks that can shrink or wrap**: `repeat(auto-fit, minmax(min(100%, 64px), 1fr))`, or `minmax(0, 1fr)` tracks. Never a fixed count of `1fr` tracks for a row of days or weeks (`repeat(8, 1fr)` cannot shrink below its words), and give a flex or grid child `min-width: 0`.
- **Words that may wrap**: no `white-space: nowrap` on anything longer than a word or two, and `overflow-wrap: anywhere` where a long name may stand.
- **SVG with `width: 100%` and `height: auto`**, never a fixed width.

## Honest drawings

A picture claims things by its shape. Make it claim only what the transcript holds.

- **Write each link as a sentence first**: *opening day needs the permit*. If nobody said that sentence or plainly meant it, there is no link to draw. Then label the link with its verb: *needs*, *comes before*, *blocks*.
- **An arrow for cause only when someone said cause.** *Sales fell after the roadworks* is order. Draw it as order.
- **To scale only from numbers that were said.** Choose the scale once, with room for what may come (a later date, a larger figure), and say it in the `aria-label`, so that a later edit moves one mark and not the whole picture. Where a number was not said, the scale stops: a gap marked *Not said*, never a mark at a guessed place.
- **Bars from zero**, one scale, each bar with its value in words. An estimate is called an estimate, with whose it is.
- **Unknown is not zero.** A missing value is *Not said*. It gets no bar.
- **A time line marks its unit along its axis** (weeks, days), or says *in order, not to scale*. Steps at even gaps say nothing about how long.
- **Size, position and colour say nothing by accident.** The bigger shape, the first place and the strong colour read as *more*, *first* or *more supported*. Give them only to what the meeting gave them to.
- **A sum or a gap that nobody said is our own count.** You may draw figures that were said on one scale, so the gap shows by itself. The words that name the gap, when nobody named them, stand only in the caption, one short sentence that begins *By our count* and says the plain result: *By our count: 58k against the 50k budget*. A count that needs an *if* is a guess: leave it out.
- **Count only from what was said.** A sum, a span or a date starts from figures and dates that someone said. Never count from today's date or the Recording's date, and never turn a weekday or *next week* into a calendar date nobody gave.
- **A plan from a photo is the photo's**, not agreed. A correction said aloud goes into the drawing itself.
- **The same relations in words**, in the drawing's `aria-label`, and no more than the drawing and its labels say.

## Labels

- **A label sits on or beside its thing**, never in a legend that the eye must travel to. A word or two, which the reader knows without a key.
- **Labels in HTML** sit at `--font-size-m` or larger and wrap; that is one reason to prefer HTML.
- **SVG text at 13 px, in a `viewBox` about 300 wide.** The board's CSS draws an `svg` at most 480 px wide, so its labels run from 13 px on a phone, where the board is about 300 px wide, to about 20 px on a laptop. Nothing a reader must read goes under 13 px; where the labels must stay small on a laptop too, put them in HTML. A much wider `viewBox` makes them too small on a phone: draw that picture in HTML instead.
- **Every label inside its drawing.** The `viewBox` is the drawing's whole sheet: text past its edge is cut on every screen, and the reader loses the very word that explains the mark. At 13 px a character takes about 7 units (capitals and figures about 8.5), so a label that starts at `x` ends near `x` + 7 × its characters: keep that inside the `viewBox`'s width. With `text-anchor="middle"` half of it goes each way; with `"end"` it grows leftward from `x`, which suits a label near the right edge. Or shorten it.
- **No label across a line or a shape's edge**, and no two labels on one another. More than eight or ten labels is too busy: put the rest in a `title` or in *More*.
- **A label of another colour gets a class.** A rule such as `.picture svg text { fill: var(--ink); }` beats a `fill` attribute on one `text`, so a label meant to stand light on a deep fill is drawn dark on dark. Give that label a class, `.picture .on-deep { fill: var(--raised); }`, or set its colour in the style, never by the attribute alone.
- **Keep every qualifier in a label**: *at least 8 weeks*, not *8 weeks*.

## Colour

Colour works like a few marker pens: each one stands for one kind of thing, and the board says in words what it means.

- **The topic colour** (`--topic`, `--topic-ground`, `--topic-deep`, [notes.md](notes.md)) draws the picture's own things: its shapes, its scale, its neutral marks.
- **One strong mark for the key insight.** If everything is strong, nothing is. Where the insight is a problem (a date missed, a sum over), `var(--danger)` or `var(--warn)`, with the word that says it; where it is the leaning answer, `var(--topic-deep)`.
- **A second kind** (`--kind-blue`, `--kind-green`, `--kind-purple`, `--kind-amber`, each with its `-bg`) only where the picture has two kinds of thing to tell apart, such as two options or two teams. About four colours in all, counting the status colours.
- **Never a colour of your own, and never a name [tokens.md](tokens.md) does not list**: the page hands only those, so `var(--kind-red)` draws as nothing, or as black. A mix of two tokens with `color-mix(in oklab, …)` is fine, since both follow the theme.
- **Colour is never the only cue.** A word, a letter or a shape says the same.

## As the meeting goes on

Give each thing in it its own `id` (a `g` around a mark and its label), so that each change is one small edit and the page marks just that part ([edits.md](edits.md), *A figure that moves, and the picture with it*). When a figure changes aloud, its mark and its label change in the same call. What may move and what may not is canvas.md's *Stays in place*; a second question's picture goes at `<!-- /below -->`.
