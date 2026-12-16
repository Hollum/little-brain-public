# Refusals, and what to do next

Read this when a canvas tool refuses a call. A refused call writes nothing. Its sentence never quotes the canvas. The checks run in this order, so a stale call hears `CANVAS_CHANGED` before its content is checked: after a read and a retry, the content's own refusal may come next.

| Code | What it means | What to do |
|---|---|---|
| `CANVAS_CHANGED` | Your `baseVersion` is not the live version: another client wrote, or you sent the same call twice, or the program restarted. Or `set_canvas` left out `baseVersion` where a canvas exists. The answer's structured content holds the live `version`. | Call `read_canvas`. Apply your change to what it holds now, keeping what others added, and call again with the new version. If your change is already there (a call whose answer was lost), send nothing. |
| `NO_CANVAS` | The subject has no canvas: it was never made, or it was taken away, perhaps by the person on the page. | If you were about to make the first one, call `set_canvas` without `baseVersion`. If you were editing one that is gone, stop and tell the person; make a new one only if they ask. An empty `set_canvas` on no canvas has nothing to take away. |
| `EDIT_NOT_FOUND` | Edit number `edit` (counted from 0) found no match. Edits before it were fine, but nothing was written. | Read the canvas and copy `oldText` exactly, white space included. Your mirror has drifted from the canvas: replace it with what you read. |
| `EDIT_NOT_UNIQUE` | Edit number `edit` matched `count` times. | Add more of the surrounding text, for example the part's `id`. Anchors must each be unique. |
| `CANVAS_TOO_LARGE` | The result would be over 122880 bytes. `bytes` and `limit` are given. Rarely, the sentence says instead that the canvas has reached the most versions a canvas can have. | Shorten text, simplify a chart, remove a part that is no longer needed, or a `data:` image. For the most versions: write nothing more to it and tell the person. Take it away only if they ask, since no new canvas can be made for that transcript after. |
| `CANVAS_CONTENT_REFUSED` | A content rule failed. `rule`, `offset` (bytes into the content) and, where there is one, `name` (the element or attribute) are given. | See the rules below. Fix the part at that offset and send it again. |
| `SLOW_DOWN` | Your client made 60 writes in the last 60 s. `retryAfterSeconds` is given. | Wait that long. Then put several changes into one `edit_canvas`; one call takes up to 64 edits. |
| `CANVAS_OFF` | The person turned this transcript's canvas off, or a record of the switch could not be read. Nothing was written. A canvas that exists is kept, but not shown on any screen or link. `read_canvas` still answers it, with a notice that says it is off. | Do not write to it, and do not ask the person to turn it on: they turned it off on purpose, and asking again pushes them. They turn it on themselves on the transcript's page. Keep notes in the wiki or answer in your own words instead. |
| `NOTHING_RECORDS` | No subject was named and nothing records. | Name the transcript by `recordingId`, `audioFile` or `path` (`list_recordings` gives them). Do not start a Recording unless the person asked for one. |
| `NOT_FOUND` | The subject is not here, or is a Temporary transcript this computer no longer holds. | Check the id with `list_recordings`. A Temporary transcript that was wiped is gone, with its canvas: stop. |
| `NOT_CONNECTED` | This store root names no main storage, so a kept transcript's canvas cannot be written. | Tell the person; [settings.md](../setup/settings.md) covers choosing where the memory lives. |
| `BACKGROUND_RUN` | The background ingest's run called a canvas tool. Nobody watches that run. | Do not use a canvas in that run. |

An invalid call (a schema error, two subjects at once, more than 64 edits or 64 KiB of `oldText`) names the rule it broke. Fix the call.

## The content rules, by `rule`

| `rule` | Refused | Fix |
|---|---|---|
| `encoding` | A control character other than tab and line break, or text that is not UTF-8 | Remove it. |
| `script` | A `script` element, also inside SVG or inside a `style` element's text | Remove it. The page shows a change by itself, and any motion of a Canvas is CSS alone (canvas.md, *Writing a change*). |
| `handler` | An attribute whose name begins with `on` | Remove it. |
| `frame` | `iframe`, `frame`, `frameset`, `object`, `embed`, `applet`, `portal`, `fencedframe` | Draw what it showed as HTML or inline SVG. |
| `form` | `form`, `input`, `textarea`, `select`, `button` | Draw a box to tick as ☐ or ☑, or a shape. |
| `document` | `meta`, `link`, `base`, and `html`, `head` or `body` tags | Send only what stands inside a body, with `style` elements. |
| `address` | An address outside the canvas in an attribute (`href`, `src`, `cite`, `data`, `poster` and others) or in a CSS `url()` | Use inline SVG, a fragment such as `#arrow`, or a `data:` image of PNG, JPEG, WebP or GIF in an `img` `src` or an SVG `image` `href`. Write a link's address as plain text. `data:image/svg+xml` is refused: put the SVG inline. |
| `import` | `@import` in CSS | Put the rules in a `style` element. |
| `elements` | More than 4,000 elements, or nesting deeper than 64 | Make it simpler. |
| `elements` | A tag inside which more than 16 other tags begin | Close every quotation mark of its attributes, and write a `<` in text as `&lt;`. |
| `elements` | A tag, end tag or comment in a `style` element's text, or in the text of a `title`, `xmp`, `noscript`, `noembed` or `noframes` element | Keep only CSS in a `style` (a `<` in it as `\3c`), and only text in the others (a `<` as `&lt;`). |
| `elements` | An end tag that holds more than its name, such as `</p class="x">` | Write an end tag as `</name>`, with nothing between its name and its `>`. |
| `elements` | A CDATA section, `<![CDATA[`, anywhere | Write its text as text, with a `<` as `&lt;` and a `&` as `&amp;`. |
| `file` | `data-file` on any element but an `img` | Put `data-file` on an `img` alone, such as `<img data-file="image 1" alt="…">`. |
| `file` | A `data-file` value that holds `&` | Write the label as `read_transcript` prints it, such as `image 1`, with no `&`. |
| `file` | More than 32 different files named by `data-file` | Name at most 32 different files in one canvas. |
| `empty` | An `edit_canvas` whose result is empty | To take the canvas away, call `set_canvas` with an empty `content`, and only at the person's ask. |

The check leans to refusing. It reads a CSS comment as CSS, so a forbidden word inside one is refused. It refuses every `image-set(`, `image(` and `src(` in CSS, whatever they hold. A character reference it does not decode inside an address makes the address refused.
