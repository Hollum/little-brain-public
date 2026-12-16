# Two sketches of a picture

Read this when you build the picture. These are two small sketches, both in HTML and CSS, to show the mechanics: the slot, the ids, the scale, the labels and the strong mark. They are not a layout to copy. Draw this meeting's own picture in the form [diagrams.md](diagrams.md) gives for its question, and use these only for how the parts are put together. HTML keeps the words at the type tokens' sizes at every width, lets the picture span the board on a laptop, and never pushes past a phone's edge when every width is a percentage. SVG is for shapes (diagrams.md, *Build it in the plainest way*).

Both stand in the board's picture slot as a `figure` with `id="picture"` and the class `picture`, whose CSS is in the board's first `style` element ([notes.md](notes.md)). A `style` element at the start of the figure holds what only this picture needs. A `figcaption`, where the picture needs one, says the insight in a line, under 12 words, and marks it in plain words where nobody said it.

## A time scale: will it be in time?

The meeting said: eleven weeks are left until the opening on 1 April, the permit takes at least eight weeks, and the fit-out takes five weeks once the permit has come. It decided to open on 1 April only if the permit has come. Nobody added the weeks up. The picture draws each span to one scale, so the reader sees the fit-out run past the date, and the caption says the overrun in plain words as our own count.

```html
<figure id="picture" class="picture">
<style>
  .weeks { position: relative; display: grid; gap: var(--space-l); padding: var(--space-3xl) 0 var(--space-s); }
  .weeks .row { display: grid; gap: var(--space-xs); }
  .weeks .track { position: relative; height: 40px; }
  .weeks .bar, .weeks .over { position: absolute; top: 0; bottom: 0; border-radius: var(--radius-control); }
  .weeks .bar { background: var(--topic-mark); }
  .weeks .over { background: var(--danger); }
  .weeks .date { position: absolute; top: 0; bottom: 0; border-left: 2px solid var(--topic-deep); }
  .weeks .date b, .weeks .start { position: absolute; top: 0; white-space: nowrap; font-weight: var(--font-weight-semibold); }
  .weeks .date b { left: var(--space-xs); }
  .weeks .start { left: 0; }
  .weeks .axis { position: relative; height: 24px; border-top: 1px solid var(--line-strong); color: var(--muted); font-size: var(--font-size-m); }
  .weeks .axis span { position: absolute; top: var(--space-2xs); translate: -50% 0; white-space: nowrap; }
  .weeks .axis span:first-child { translate: 0 0; }
  .weeks .axis span:last-child { translate: -100% 0; }
</style>
<div id="weeks" class="weeks" role="img" aria-label="To scale: the whole width is 16 weeks. 11 weeks are left until 1 April. The permit takes at least 8 weeks. Then the fit-out takes 5 weeks. By our count, the fit-out ends at least 2 weeks after 1 April.">
<span class="start">Today</span>
<div id="t-date" class="date" style="left:68.75%"><b>1 April</b></div>
<div id="t-permit" class="row"><span>Permit: 8 weeks or more</span><div class="track"><span class="bar" style="left:0;width:50%"></span></div></div>
<div id="t-fitout" class="row"><span>Then fit-out: 5 weeks</span><div class="track"><span class="bar" style="left:50%;width:31.25%"></span><span class="over" style="left:68.75%;width:12.5%"></span></div></div>
<div class="axis"><span style="left:0">0</span><span style="left:25%">4</span><span style="left:50%">8</span><span style="left:75%">12</span><span style="left:100%">16 weeks</span></div>
</div>
<figcaption id="t-late"><b>By our count:</b> at least 2 weeks late for 1 April</figcaption>
</figure>
```

What to take from it:

- **One scale, chosen once, and marked**: the whole width is 16 weeks, so a week is 6.25 %, with the weeks marked along the axis so the bars do not float, with room on the right for a later date. Every place and width is a percentage, so the picture spans the board on a laptop and fits a phone. A span that changes aloud changes its `left` or `width`, its label and the `aria-label` in one edit, and nothing else moves.
- **Its size**: the bars 40 px high, the words at the base size and the caption a step up, so that even two rows take about 230 px, near a third of a laptop's first screen. A picture of a few rows sets its own heights so; one of many rows is tall already.
- **The labels stand above their rows**, at the type tokens' sizes, so they wrap rather than run out of the picture, and none crosses the date's line.
- **Filled, and one strong mark**: the spans are filled in the topic's mid tone, with no empty outline and no empty track, and only the overrun is red. The caption stays in ink, its *By our count* in the deep tone, and says *late* in words, so that colour is not the only cue and no line of text shouts.
- **The qualifiers stay**: *or more*, and *then*, since the fit-out starts only once the permit has come. The caption's sum keeps *at least*.
- **Only figures that were said.** The eleven weeks are the meeting's own figure. Had the meeting given only the date, the picture would not count weeks from today or from the Recording's date: it would show the 13 weeks of work and say that the start is not said.
- **The headline states the outcome**: the meeting decided to open on 1 April only if the permit has come, so that is the headline. Our count, which nobody said, is the caption, plainly marked, never the headline.

## Options side by side in HTML: which one?

The meeting weighed three ways to staff the harbour kitchen. Boxes with words are HTML, so the words keep their token sizes and the boxes wrap to one column on a phone. It has no caption: the fate words already say the insight, and *now* says whose leaning it is.

```html
<figure id="picture" class="picture">
<style>
  .sides { flex: 1 1 100%; list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 170px), 1fr)); gap: var(--space-s); }
  .sides li { display: grid; gap: var(--space-2xs); align-content: start; padding: var(--space-s) var(--space-m); border: 1.5px solid var(--line-strong); border-radius: var(--radius-card); }
  .sides .fate { color: var(--muted); font-size: var(--font-size-m); font-weight: var(--font-weight-semibold); }
  .sides .point { font-weight: var(--font-weight-medium); }
  .sides li.lean, .sides li.chosen { border-color: var(--topic-deep); background: var(--topic-ground); }
  .sides li.lean .fate, .sides li.chosen .fate { color: var(--topic-deep); }
  .sides li.chosen { border-width: 2.5px; }
  .sides li.out { border-style: dashed; color: var(--muted); }
</style>
<ul id="sides" class="sides" aria-label="Three ways to staff the harbour kitchen. Moving two bakers is disputed. Two of them lean towards hiring a head baker. Baking in the old town and driving over was dropped.">
<li id="o-move" data-kind="proposal" data-status="disputed" title="Mei: the old town runs short on market days. Pål: it costs nothing extra."><span class="fate">Disputed</span><b>Move two bakers</b><span class="point">Mei against, Pål for</span></li>
<li id="o-hire" class="lean" data-kind="proposal" data-status="proposed" title="Two of them lean towards it"><span class="fate">Leaning</span><b>Hire a head baker</b><span class="point" title="Pål's figure">About 55k a month</span></li>
<li id="o-drive" class="out" data-kind="proposal" data-status="superseded" title="Nobody wants the early drive"><span class="fate">Dropped</span><b>Bake here, drive over</b></li>
</ul><!-- /sides -->
</figure>
```

What to take from it:

- **Each option's fate in a word**, in its markup too, and the leaning one in the topic colour, with whose leaning it is in its `title`.
- **The point that decides between them** in medium weight, a few words each, its reason or its source in a `title`. A point nobody raised is not added, and one nobody answered says *not said*.
- **A new option joins at `</ul><!-- /sides -->`.** A fate that changes is one edit of the option's word, class and `data-status` together.
- **The frame does not repeat it.** While the picture holds the options' fates, *Still open* does not list them again; it holds what the picture cannot, such as who covers market days. A decision is the exception: an option that is decided also stands in *Decided* (canvas.md, *Few words*).

## When a part is no longer needed

Remove it with an edit whose `newText` is empty, only when a line of the meeting is behind it: an option withdrawn by its proposer, a slip corrected. An option the meeting dropped stays where the reader saw it: in the picture, marked *Dropped*, when the picture holds the options; otherwise as a line in *More* ([notes.md](notes.md)). An image of your own is a `data:` image of PNG, JPEG, WebP or GIF in an `img` `src`, and it counts against the 120 KiB. Inline SVG or HTML is almost always smaller.
