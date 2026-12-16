# The board

Read this before the first `set_canvas`. It is the board that canvas.md describes, as a live meeting starts it. Change its look for each meeting, but keep these four things, because the server and the page enforce them or depend on them:

- No script, no handler, no form control, no address but a fragment (canvas.md, *What a canvas may hold*).
- Every part that a later edit may touch has its own `id`. The page finds a change by `id`.
- Every list that grows ends with an end comment as its anchor, `</ul><!-- /tasks -->`.
- Every colour, font size, space and corner is a token, `var(--name)` ([tokens.md](tokens.md)), or a mix of tokens. Line widths, a layout's widths, a small mark's size and sizes inside an SVG are plain numbers, since no token holds them.

The server reads the inside of a `style` element as markup: keep `<` out of the CSS, write no CSS comments, and keep out `@import`, `image(`, `image-set(`, `src(` and `cross-fade(`. In one rule, write no longhand after a shorthand that holds a `var()`: the frame then empties the whole shorthand.

## The board as it starts

```html
<style>
  .board { --topic: var(--kind-blue); --topic-ground: color-mix(in oklab, var(--topic) 12%, var(--raised)); --topic-mark: color-mix(in oklab, var(--topic) 55%, var(--raised)); --topic-deep: color-mix(in oklab, var(--topic) 70%, var(--ink)); display: grid; gap: var(--space-3xl); max-width: 860px; color: var(--ink); line-height: 1.5; }
  .board p, .board h1, .board h2, .board h3, .board figure { margin: 0; }
  .head { display: grid; gap: var(--space-m); padding: var(--space-xl) var(--space-xl) var(--space-l); border-radius: 0 0 var(--radius-card) var(--radius-card); background: var(--topic-ground); border-top: 4px solid var(--topic-deep); }
  .head h1 { max-width: 30ch; overflow-wrap: anywhere; text-wrap: balance; font-family: var(--font-heading); font-size: var(--font-size-3xl); font-weight: var(--font-weight-semibold); line-height: 1.15; }
  .now { max-width: 60ch; padding-top: var(--space-m); font-size: var(--font-size-xl); line-height: 1.4; border-top: 1px solid var(--topic-mark); }
  .now b { margin-right: var(--space-s); color: var(--topic-deep); font-size: var(--font-size-m); font-weight: var(--font-weight-semibold); }
  .picture { display: flex; flex-wrap: wrap; align-items: end; gap: var(--space-l) var(--space-2xl); }
  .picture > div, .picture > ul, .picture > ol { flex: 1 1 100%; min-width: 0; }
  .picture svg { display: block; flex: 1 1 300px; min-width: 0; max-width: 480px; height: auto; }
  .picture svg text { font-family: var(--font-ui); font-size: 13px; fill: var(--ink); }
  .picture svg .soft { fill: var(--muted); }
  .picture figcaption { flex: 1 1 100%; max-width: 60ch; font-size: var(--font-size-l); }
  .picture figcaption b { color: var(--topic-deep); font-weight: var(--font-weight-semibold); }
  .frame { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 320px), 1fr)); gap: var(--space-2xl) var(--space-3xl); }
  .frame h2, .own h2 { margin-bottom: var(--space-s); padding-bottom: var(--space-xs); font-family: var(--font-heading); font-size: var(--font-size-xl); font-weight: var(--font-weight-semibold); border-bottom: 2px solid var(--topic-deep); }
  #open { grid-column: 1 / -1; columns: 3 220px; column-gap: var(--space-3xl); }
  #open > h2 { column-span: all; }
  .group { break-inside: avoid; margin-bottom: var(--space-l); }
  .group h3 { margin-bottom: var(--space-2xs); font-size: var(--font-size-m); font-weight: var(--font-weight-semibold); color: var(--topic-deep); }
  #g-nobody h3 { color: var(--warn); }
  .frame ul, .more ul { list-style: none; margin: 0; padding: 0; display: grid; gap: var(--space-s); }
  .frame li { position: relative; padding-left: var(--space-l); }
  .frame li::before { content: "–"; position: absolute; left: 0; color: var(--muted); }
  #decided li::before { content: "✓"; color: var(--topic-deep); font-weight: var(--font-weight-semibold); }
  #tasks li::before { content: "•"; color: var(--topic-deep); }
  #decided li.none { padding-left: 0; color: var(--muted); }
  #decided li.none::before { content: ""; }
  .frame b { font-weight: var(--font-weight-semibold); }
  .frame small, .own small { display: block; color: var(--muted); font-size: var(--font-size-m); }
  .group:not(:has(li)) { display: none; }
  .misheard { max-width: 60ch; color: var(--muted); font-size: var(--font-size-m); }
  .misheard b { color: var(--ink); font-weight: var(--font-weight-semibold); }
  .misheard:empty { display: none; }
  .own { display: grid; gap: var(--space-s); max-width: 60ch; padding-left: var(--space-l); border-left: 2px dashed var(--line-strong); font-size: var(--font-size-m); }
  .own h2 { color: var(--muted); font-size: var(--font-size-m); border-bottom: 0; }
  .more summary { color: var(--muted); cursor: pointer; }
  .more ul { margin-top: var(--space-s); color: var(--muted); font-size: var(--font-size-m); }
  .frame > div:not(:has(li)), .frame:not(:has(li)), .own:not(:has(div)), .more:not(:has(li)) { display: none; }
</style>
<div class="board">
<header id="head" class="head">
<h1 id="point">Can we open by the harbour this spring?</h1>
<p id="now" class="now" title="Follows the meeting from 0:00."><b>Now</b><span id="now-text">The meeting starts.</span></p>
</header>
<!-- /picture -->
<section id="frame" class="frame" aria-label="Decided, who does what, and what is still open">
<div id="decided"><h2>Decided</h2><ul>
<li id="none" class="none" data-kind="decision" data-status="open">Nothing decided yet</li>
</ul><!-- /decided --></div>
<div id="tasks"><h2>Who does what</h2><ul>
</ul><!-- /tasks --></div>
<div id="open"><h2>Still open</h2>
<div id="g-questions" class="group"><h3>Questions</h3><ul>
</ul><!-- /questions --></div>
<div id="g-proposed" class="group"><h3>Proposed</h3><ul>
</ul><!-- /proposed --></div>
<div id="g-disputed" class="group"><h3>Disputed</h3><ul>
</ul><!-- /disputed --></div>
<div id="g-suggest" class="group"><h3>To suggest</h3><ul>
</ul><!-- /suggest --></div>
<div id="g-hoped" class="group"><h3>Hoped for, not arranged</h3><ul>
</ul><!-- /hoped --></div>
<div id="g-offered" class="group"><h3>Offered, not taken</h3><ul>
</ul><!-- /offered --></div>
<div id="g-nobody" class="group"><h3>Nobody took it</h3><ul>
</ul><!-- /nobody --></div>
<div id="g-parked" class="group"><h3>Parked</h3><ul>
</ul><!-- /parked --></div>
</div>
</section>
<p id="misheard" class="misheard" title="What the transcript may have got wrong"></p>
<!-- /below -->
<aside id="own" class="own" aria-label="The canvas's own notes">
<h2>Not said in the meeting</h2>
<!-- /own -->
</aside>
<details id="more" class="more"><summary>More from the meeting</summary><ul>
</ul><!-- /more --></details>
</div>
```

The CSS hides each list and each group of *Still open* while it is empty, the frame while all three lists are, *May be misheard* while it holds no words, and the own notes and *More* until they hold something, so an empty part shows no heading and keeps its anchor for the first append. Leave out the line *Nothing decided yet* where nobody is there to decide (canvas.md, *Not every session decides*), and remove it in the call that makes the headline say *Nothing decided yet*, so that it is said once. For a finished transcript, the same board goes out already filled, its picture in place ([after-the-meeting.md](after-the-meeting.md)).

*Still open* is grouped by state, one short heading for each, so that a reader sees at once how open each thing is: *Questions*, *Proposed* (put forward, the line saying whose leaning it is: *A hired head baker; two of them lean to it*), *Disputed*, *To suggest* (to someone who decides, and the line says to whom), *Hoped for, not arranged*, *Offered, not taken*, *Nobody took it*, and *Parked*. Each group has its own anchor; a group with no line stays hidden. A line in a group carries no status word of its own, since its heading says it.

`misheard` is the one line *May be misheard*, at the end of the face: names, numbers or dates that the transcript makes doubtful, at most three, each with its alternative (*<b>May be misheard:</b> Ines or Inge. 15 or 50 trays.*). It stays empty, and so hidden, while there are none ([edits.md](edits.md), *May be misheard*).

The picture's slot is the comment `<!-- /picture -->`. The picture joins there by an edit once the meeting's question is clear ([edits.md](edits.md), *Place the picture*). A second picture, or a photo that is not the picture, joins at `<!-- /below -->`.

The layout is one column, and it does not change when a part fills: *Decided* and *Who does what* stand side by side on a laptop and one under the other on a phone, and *Still open*, the list that grows longest, runs the full width below them, its groups flowing into as many columns as fit, so no list leaves a hole beside a long one. The own notes are a row of their own. Keep it so when you change the look. A layout that switches when a note appears moves everything a reader had found.

## The look of this meeting

The CSS above is one look, not the look. Each board should look like its meeting, within the page's design system:

- **The topic colour.** Set `--topic` to the kind that suits the subject: `var(--kind-blue)`, `var(--kind-green)`, `var(--kind-purple)` or `var(--kind-amber)`. The three mixes follow it in light and dark, because they mix tokens: `--topic-ground` is a quiet ground (10 to 16 % of the kind into `var(--raised)`), `--topic-mark` a mid tone (about 55 %) for a filled bar, a drawing's tint or a hairline, and `--topic-deep` a deep tone (about 70 % of the kind into `var(--ink)`) for the band's rule, the headings' rules, a list's marks and the picture's strongest own marks. One topic colour, used in these three strengths, is the board's look; a second kind only where the picture must tell two kinds of thing apart. Mix a token only with another token: a literal colour in a mix does not follow the theme. Green sits near `--done` and amber near `--warn` ([tokens.md](tokens.md)), so do not pick a topic colour next to the status colour that the key insight uses.
- **Words on a mix.** On `--topic-ground`, words are `var(--ink)`, and `var(--muted)` only on a ground of 16 % or less, where it still reads. On `--topic-deep`, words are `var(--raised)`, which turns light where the deep tone is dark and dark where it is light.
- **A finished band.** The headline band is a quiet ground with a deep rule along its top, the headline set large and balanced, and *now* under a hairline, its label in the deep tone. It is the board's coloured area: the rest stands on the page's own ground.
- **Lists that read like a set page.** Each list has a heading in the heading face with a deep rule under it, its lines hang from a small mark (✓ for decided, • for a task, – for what is open) with the words aligned after it, a reason in a smaller grey line under its line, and an even rhythm between lines. The groups of *Still open* are headed in the deep tone, never in grey, which reads as switched off.
- **Fills, not empty outlines.** A bar, a block or a mark is filled (`--topic-mark`, or `--topic-deep` for the strongest), with its value written on or right beside it. An outlined empty box reads as a field to type in, and a pale fill vanishes in dark mode.
- **One alarm at most.** A status colour marks a status in a word; red is for the one thing that is late, short or over, inside the picture, never a whole line of text in red.
- **What may change.** The band's weight (a ground with a rule, or a rule alone on the page), the picture's size and where its words stand, how the lists are marked. What stays: the places of the parts, their ids and anchors, the type families (`--font-heading` for the headline, `--font-ui` for the rest) and sizes from the type tokens.
- **Size.** The headline at `--font-size-3xl` or `--font-size-2xl`, *now* at `--font-size-xl`, the frame at the base size of 16 px, nothing a reader must read below `--font-size-m`. Lines under about 60 characters. Capitals and spaced letters on every heading make a page look generated, and read slower.

## The frame's lines

Each line is one thing, about 8 words (a qualifier, a key figure or a reason may add a few), with its `id`, its `data-kind` and its `data-status`. The words for each status are in [what-was-said.md](what-was-said.md), *The words*.

```html
<li id="d1" data-kind="decision" data-status="decided" title="5:06, Ines proposed, Pål and Mei agreed">Open on 1 April, only if the permit has come<small>For the spring trade</small></li>
<li id="a1" data-kind="action" data-status="committed" title="6:48"><b>Pål</b> calls the landlord by Friday</li>
<li id="q1" data-kind="question" data-status="open">Who covers the old town on market days?</li>
<li id="q2" data-kind="proposal" data-status="disputed" title="9:30, Mei against, Pål for">Closing the old town on Mondays</li>
<li id="s1" data-kind="proposal" data-status="proposed" title="Agreed to ask; the landlord decides"><b>To the landlord</b> a lease that starts in March</li>
<li id="h1" data-kind="proposal" data-status="open">A tasting day in May, nobody to run it</li>
<li id="a3" data-kind="action" data-status="open">Mei can ask a second landlord</li>
<li id="a2" data-kind="action" data-status="open">Fix the proofer's door</li>
<li id="q3" data-kind="proposal" data-status="deferred">A second oven, until the permit comes</li>
```

`d1` goes in *Decided*, its condition in its line and its reason in a few words in its `small`, where a reason was said. `a1` alone goes in *Who does what*, which holds only tasks someone took, the owner first and in bold, because the owner is the point. The rest go in *Still open*, each in its group, in the order above: `q1` *Questions*, `q2` *Disputed*, `s1` *To suggest*, `h1` *Hoped for, not arranged*, `a3` *Offered, not taken*, `a2` *Nobody took it*, `q3` *Parked*. A task nobody took and an offer nobody turned into a task move to *Who does what*, keeping their `id`, when someone takes them. A fact that was said is no task: it goes in *More*. A line's time and who said what are in its `title`. While nothing is decided, *Decided* holds the line *Nothing decided yet*, and the call that adds the first decision removes it ([edits.md](edits.md), *The first decision*). An option the meeting dropped stays where the reader saw it: in the picture, marked *Dropped*, when the picture holds the options ([parts.md](parts.md)); otherwise it is a line in *More*, with its reason: *Dropped: a food truck, nowhere to park it*.

## A reason behind a press

A decision or an open item may hold its reason, who said it and when, behind a press, so the face stays one line. The reveal is the one motion a board makes of its own, and it answers the person's press: what opened fades in and settles a few pixels, in `opacity` and `translate` alone, on the design system's motion tokens, and not at all under reduced motion.

```html
<style>
  .frame details summary { cursor: pointer; list-style: none; }
  .frame details summary::-webkit-details-marker { display: none; }
  .frame details summary::after { content: " +"; color: var(--muted); }
  .frame details[open] summary::after { content: " −"; }
  .frame details summary:hover { color: var(--topic-deep); }
  .frame details .why { margin-top: var(--space-2xs); color: var(--muted); font-size: var(--font-size-m); }
  .frame details[open] .why { animation: why-open var(--duration-enter) var(--ease-enter) both; }
  @keyframes why-open { from { opacity: 0; translate: 0 calc(-1 * var(--space-2xs)); } to { opacity: 1; translate: 0 0; } }
  @media (prefers-reduced-motion: reduce) { .frame details[open] .why { animation: none; } }
</style>
<li id="d2" data-kind="decision" data-status="decided"><details><summary>Hire a head baker for the harbour</summary><p class="why">Pål proposed it at 9:02, and Mei and Ines agreed. Moving two bakers would leave the old town short.</p></details></li>
```

The frame gives each `summary` `tabindex="-1"` and lays its own toggle over it for the keyboard, and it keeps a `details` the person opened or closed as they left it across versions (CANVAS.md 13.5). Write no `open` on it yourself: the person decides what is open. Until the frame keeps unchanged parts, an item left open plays its reveal again when a new version arrives, so keep it short and calm. The line's `id` stays on the `li`, so edits to it work as for any line ([edits.md](edits.md)).

## Not said in the meeting

Name the source on every found line. Keep longer lists in a closed details element here. A note from the wiki says what the page says, briefly, and how far it bears on the point (a page about a neighbouring matter does not answer a question about this one). A note of your own says it is yours.

```html
<div id="m1"><p>The lease on the harbour unit ends in May, so a spring opening needs a new lease anyway.</p><small>From your page <i>Harbour unit</i></small></div>
<div id="m2"><p>Nobody asked who covers the old town if the harbour shop is busier than planned.</p><small>A question the canvas adds</small></div>
```

## More from the meeting

Short lines, in the meeting's own order: an option set aside with what happened to it (*Dropped: a food truck, nowhere to park it.*), a fact that was said and that nobody must act on (*The harbour unit has no gas line.*), the longer reasons behind a line of the frame, and figures that the picture does not hold. Nothing a reader must act on lives only here, and a decision's key figure stays in its own line, not only here.

An item may hold its own short `details`, *How we got here*, with three to five steps of the talk in whole sentences and no times. The face stays short; the reader who wants more opens it.

## The photo and its pins

A whiteboard or a page that the meeting photographed is often a good picture of the subject, because the people drew it themselves. When it answers the meeting's question, it may be the picture: the same figure as below, but with `id="picture" class="picture photo"`, in the slot at `<!-- /picture -->`. Otherwise it joins at `<!-- /below -->` as shown, with `id="photo" class="photo"`, small enough to leave the picture and the frame on the first screen.

The page puts the transcript's photo in for you: write an `img` with `data-file` set to the photo's label as `read_transcript` gives it (`[12:40 image 1]` is `image 1`), with no `src`, and always an `alt`, which a reader sees where the photo cannot be drawn. Name only a photo that `read_transcript` lists. Look at the photo first (`read_transcript_images`), so that each pin stands on what it marks. Pins are placed in per cent of the photo's width and height, and each pin's number is the number of the line or label it explains.

```html
<style>
  .photo { display: grid; gap: var(--space-xs); max-width: 560px; }
  .photo .frame-photo { position: relative; overflow: hidden; border: 1px solid var(--line); border-radius: var(--radius-card); }
  .photo img { display: block; width: 100%; height: auto; }
  .pin { position: absolute; translate: -50% -50%; display: grid; place-items: center; width: 26px; height: 26px; border: 2px solid var(--raised); border-radius: var(--radius-pill); background: var(--topic-deep); color: var(--raised); font-size: var(--font-size-m); font-weight: var(--font-weight-semibold); transition: scale var(--duration-hover) var(--ease-standard); }
  .photo figcaption { color: var(--muted); font-size: var(--font-size-m); }
  .n { display: inline-grid; place-items: center; width: 20px; height: 20px; margin-right: var(--space-2xs); border-radius: var(--radius-pill); background: var(--topic-deep); color: var(--raised); font-size: var(--font-size-s); font-weight: var(--font-weight-semibold); }
  .frame-photo:has(img:not([src])) .pin, .board:has(.frame-photo img:not([src])) .n { display: none; }
  .board:has(.pin[data-n="2"]:hover) [data-pin="2"], [data-pin="2"]:hover { background: var(--topic-ground); }
  .board:has([data-pin="2"]:hover) .pin[data-n="2"], .pin[data-n="2"]:hover { scale: 1.25; }
  @media (prefers-reduced-motion: reduce) { .pin { transition: none; } }
</style>
<figure id="photo" class="photo">
<div class="frame-photo">
<img data-file="image 1" alt="The whiteboard at the end of the meeting: the two shops on the left, the week's rota on the right.">
<span class="pin" data-n="2" style="left:31%;top:40%" title="The two shops, as the meeting drew them">2</span>
</div>
<figcaption>The whiteboard at the end. The numbers point to the lines that explain them.</figcaption>
</figure>
```

The page gives the `img` its `src` only once the picture is there, so the rule `.frame-photo:has(img:not([src])) .pin` hides the pins until then, and the same rule hides the lines' numbers, so that no number points at nothing. The line that pin 2 explains carries `data-pin="2"` and begins with the number: `<li id="q2" data-pin="2" …><span class="n">2</span>Closing the old town on Mondays</li>`. Write one pair of hover rules for each pin.

The photo stays the photo's word. What only the photo shows is marked as the photo's, and a correction said aloud goes into your picture or your line, not onto the photo.
