# The illustration

Read this once, when you first place the picture, and not while you write a line. Where one fact of the meeting can be drawn on the thing it is about, the board has **one illustration**: a small drawing of what the headline is about, drawn as the choice or the risk it is, as a good note-taker sketches it beside the notes. It is what a reader remembers, and it is also where a board most easily lies, so it follows the same rules as every word.

## What to draw

Draw the thing the headline is about, in the form that shows its choice or its risk:

- **A fork**: the open question, its condition and the ways it can go, each with what follows (*permit by 15 March? yes: open with the oven; no: cold bread*).
- **The object with the measure that matters**: the oven with its width against the door's, the one number that decides.
- **A before and after**: the same few things twice, what would change marked.

Never a plan of a place or a scene for its own sake: a floor plan that only shows where things stand is decoration, and decoration costs a glance. A drawing that carries no fact of the meeting is left out. **One per board**: a second question gets its own picture below the frame ([diagrams.md](diagrams.md)), and no second sketch. Where the headline's question is the thing itself (*will the oven go through the door?*), the sketch is the picture. Where the picture already draws this choice, no sketch; for *Each fact once* (canvas.md) the sketch counts as the picture, so *Still open* does not repeat what it shows.

## Where it stands

With the picture it belongs to, in the same `figure`, right after the picture and its caption, never alone further down the board or below the frame. Its rules join the figure's one `style` element at the start of the figure ([edits.md](edits.md), *Place the picture*); the sketches below carry their own `style` only so that each can be copied alone. It is placed in the same call as the picture and changes, like the picture, by small edits to its parts, each part in a `g` with its own `id`, never redrawn whole.

When a figure on it changes aloud (the oven turns out to be 130 cm), one call changes the label and the shape's size by the same scale, and the `aria-label` with them. Choose the scale at the first drawing with room for such a change, so the new size still fits inside the `viewBox`.

## Honest drawing

- **The outline may be any oven; what is on it must be this meeting's.** A size, a number, a position, a count, a relation (this is wider than that, this stands in front of that) is drawn only when someone said it, and as they said it.
- **To scale only from said figures**, and the `aria-label` says what is to scale and what is not (*the widths are to scale; the heights are not*).
- **A photo's content stays the photo's.** A sketch drawn from the person's photo says so in its label or `aria-label`, and a correction said aloud goes into the sketch.
- **No mood.** No smoke from the oven, no frown on a face, no sun in the window: each of those claims something nobody said.

## Style

Calm and round like the design system's icons, but a picture of a thing rather than an icon of it.

- **Few confident shapes, large enough to crop**: the thing fills its drawing, and every shape would still read if the edges were cut a little.
- **One stroke weight**, 2 units in a `viewBox` about 300 wide, with round ends and round joins. **Curves, not only boxes**: a rounded top, a knob, a curved link between two things.
- **One light direction**, from the top left. A made object has its base tone, a shadow plane on the side away from the light, a light edge on the side toward it and a flat cast shadow under it, with its true proportions where they were said and its inner edges (a door's frame, a window); a little shading, never a gradient or a texture. A diagram such as a fork needs none of it.
- **Recognisable, labelled in place**, with no legend, and no lines of fake text.
- **Never a block sized by a guess**: no bar as long as a duration nobody gave, no room as big as nobody said.
- **Colour from the topic and the tokens only**, set by a class in the figure's `style`, its rules scoped to the sketch's `id` (`#ill-oven .body`), never by a `fill` or `stroke` attribute alone: the outline in `var(--topic-deep)`, a body that only gives context in `var(--soft)`, the part that carries the fact in `var(--topic-mark)` (never a pale ground, which in dark mode reads as an empty outline), and a status colour (`var(--warn)`, `var(--danger)`) only where the fact is a status, said in its label too. Shade a form with mixes: its shadow plane `color-mix(in oklab, var(--topic-mark) 60%, var(--topic-deep))`, its light edge `var(--topic-ground)`, its cast shadow `color-mix(in oklab, var(--canvas) 65%, var(--line))`. Mixes of tokens follow light and dark, where the planes turn with the theme and still read as one form; a colour value does not.
- **Labels on the thing**, at the board's 13 px, inside the drawing by the rule of thumb of [diagrams.md](diagrams.md) (*Labels*): at 13 px a character takes about 7 units. A few short labels, a word or a short line each; past about eight the sketch is too busy. Drawn about 300 units wide, the sketch keeps its labels at 13 px on a phone.
- **Small.** Under about 30 elements, ids prefixed with `ill-` (a marker's too, `url(#ill-fork-tip)`), `role="img"` and an `aria-label` that says the fact in words. Inline SVG only: no image from outside, and no `data:image/svg+xml`.

## Three sketches

Each stands inside the picture's `figure`, after its caption. They are small on purpose, to show how a sketch is put together: one of each kind. Draw this meeting's own thing.

### The object with the measure that matters

The meeting said the new oven is 120 cm wide and the back door 90 cm. Both widths are drawn to one scale, so the reader sees the risk, that it does not go through; the sketch names no difference that nobody said.

```html
<style>
  #ill-oven .body { fill: var(--topic-mark); }
  #ill-oven .shade { fill: color-mix(in oklab, var(--topic-mark) 60%, var(--topic-deep)); }
  #ill-oven .edge { fill: none; stroke: var(--topic-ground); stroke-width: 2; stroke-linecap: round; }
  #ill-oven .line { fill: none; stroke: var(--topic-deep); stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
  #ill-oven .cast { fill: color-mix(in oklab, var(--canvas) 65%, var(--line)); }
  #ill-oven .guide { fill: none; stroke: var(--muted); stroke-width: 1; stroke-dasharray: 3 4; }
</style>
<svg id="ill-oven" class="ill" viewBox="0 0 300 190" role="img" aria-label="The oven is 120 cm wide and the back door 90 cm, drawn to one scale. The heights are not to scale.">
<g id="ill-oven-body"><ellipse class="cast" cx="154" cy="93" rx="126" ry="6"/><rect class="body" x="30" y="16" width="240" height="72" rx="8"/><path class="shade" d="M236 16 H262 Q270 16 270 24 V80 Q270 88 262 88 H236 Z"/><line class="edge" x1="42" y1="21" x2="226" y2="21"/><rect class="line" x="30" y="16" width="240" height="72" rx="8"/><rect class="line" x="52" y="30" width="124" height="32" rx="6"/><circle class="line" cx="206" cy="38" r="6"/><circle class="line" cx="206" cy="62" r="6"/><text x="114" y="81" text-anchor="middle">Oven: 120 cm</text></g>
<g id="ill-oven-door"><line class="guide" x1="60" y1="100" x2="60" y2="122"/><line class="guide" x1="240" y1="100" x2="240" y2="122"/><path class="line" d="M60 184 V132 Q60 124 68 124 H232 Q240 124 240 132 V184"/><text x="150" y="160" text-anchor="middle">Back door: 90 cm</text></g>
</svg>
```

### A fork

The meeting said: if the permit comes by 15 March, the shop opens on 1 April with the oven; if it comes later, it opens with cold bread and the oven room stays shut. Nobody knows yet which. The fork is the open question with both ways and what each brings.

```html
<style>
  #ill-fork .ask { fill: var(--topic-mark); stroke: var(--topic-deep); stroke-width: 2; }
  #ill-fork .way { fill: var(--soft); stroke: var(--topic-deep); stroke-width: 2; }
  #ill-fork .link { fill: none; stroke: var(--topic-deep); stroke-width: 2; stroke-linecap: round; }
  #ill-fork .tip { fill: var(--topic-deep); }
  #ill-fork .word { font-weight: var(--font-weight-semibold); }
</style>
<svg id="ill-fork" class="ill" viewBox="0 0 300 176" role="img" aria-label="If the permit comes by 15 March, the shop opens on 1 April with the oven. If it comes later, it opens with cold bread and the oven room stays shut. Not known yet which.">
<defs><marker id="ill-fork-tip" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path class="tip" d="M0 0 L8 4 L0 8 z"/></marker></defs>
<g id="ill-fork-ask"><rect class="ask" x="62" y="6" width="176" height="38" rx="19"/><text x="150" y="30" text-anchor="middle">Permit by 15 March?</text></g>
<g id="ill-fork-yes"><path class="link" d="M122 44 C116 70 84 68 78 94" marker-end="url(#ill-fork-tip)"/><rect class="way" x="6" y="100" width="138" height="70" rx="12"/><text class="word" x="20" y="122">Yes</text><text x="20" y="142">Open 1 April</text><text x="20" y="160">with the oven</text></g>
<g id="ill-fork-no"><path class="link" d="M178 44 C184 70 216 68 222 94" marker-end="url(#ill-fork-tip)"/><rect class="way" x="156" y="100" width="138" height="70" rx="12"/><text class="word" x="170" y="122">No, later</text><text x="170" y="142">Cold bread,</text><text x="170" y="160">oven room shut</text></g>
</svg>
```

### Before and after

The meeting said the old town has four bakers on a market day, and that moving two to the harbour would leave two. The two who would go are drawn dashed, not gone, since nobody has agreed that they go.

```html
<style>
  #ill-shift .body { fill: var(--topic-mark); stroke: var(--topic-deep); stroke-width: 2; stroke-linejoin: round; }
  #ill-shift .gone { fill: none; stroke: var(--muted); stroke-width: 2; stroke-dasharray: 4 4; }
  #ill-shift .rule { stroke: var(--line-strong); stroke-width: 1; }
</style>
<svg id="ill-shift" class="ill" viewBox="0 0 300 140" role="img" aria-label="Market day in the old town: four bakers now. If two move to the harbour, two are left. Nobody has agreed to the move.">
<g id="ill-shift-now"><text x="70" y="22" text-anchor="middle">Now: 4</text><circle class="body" cx="25" cy="58" r="9"/><rect class="body" x="13" y="72" width="24" height="30" rx="8"/><circle class="body" cx="55" cy="58" r="9"/><rect class="body" x="43" y="72" width="24" height="30" rx="8"/><circle class="body" cx="85" cy="58" r="9"/><rect class="body" x="73" y="72" width="24" height="30" rx="8"/><circle class="body" cx="115" cy="58" r="9"/><rect class="body" x="103" y="72" width="24" height="30" rx="8"/></g>
<line class="rule" x1="150" y1="30" x2="150" y2="110"/>
<g id="ill-shift-after"><text x="230" y="22" text-anchor="middle">If two move: 2</text><circle class="body" cx="185" cy="58" r="9"/><rect class="body" x="173" y="72" width="24" height="30" rx="8"/><circle class="body" cx="215" cy="58" r="9"/><rect class="body" x="203" y="72" width="24" height="30" rx="8"/><circle class="gone" cx="245" cy="58" r="9"/><rect class="gone" x="233" y="72" width="24" height="30" rx="8"/><circle class="gone" cx="275" cy="58" r="9"/><rect class="gone" x="263" y="72" width="24" height="30" rx="8"/><text x="260" y="128" text-anchor="middle">Not agreed</text></g>
</svg>
```

Before you send one, read it at 300 px wide: every label inside the drawing and on its thing, nothing a reader must read under 13 px, and every number and relation one that someone said.
