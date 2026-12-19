# Templates

Seven templates in `templates/`, each a finished, tested page built on Arya's design system
(arya-taste). Each one is a locked commitment: a real reference, a palette rule, named
typefaces, a texture and a motion language. That's what keeps the flexes recognisably
Arya's across posts. You fill the slots; you don't redesign.

## Choosing

Match the template to the *shape* of the highlight, not to the topic.

| Template | File | Reference | Pick it when the highlight is… |
| --- | --- | --- | --- |
| **Mission Report** | `mission-report.html` | 1979 airbrushed sci-fi paperback × NASA debrief | a build, a launch, an automation, a system: something with real numbers or a process |
| **Hazard Zine** | `hazard-zine.html` | photocopied punk flyer on a construction hoarding | a hot take, a pushback, a decision, "the AI told me no", a contrarian lesson |
| **Feature Spread** | `feature-spread.html` | exhibition-catalogue essay on uncoated stock | a lesson, a reflection, a quotable line, "what I learned" |
| **Showa Poster** | `showa-poster.html` | 1970s Japanese railway travel poster × Showa matchbox label | a journey, a step-by-step route, a milestone, "from A to B" |
| **Neon Terminal** | `neon-terminal.html` | a phosphor-green terminal session from a late-night build, replayed | a coding session, an automation, agents, "I built this in one chat" |
| **Axonometric** | `axonometric.html` | an exploded axonometric drawing from a 1960s Swiss service manual | a system, a stack, layers, "what's inside the thing I built" |
| **Riso Stack** | `riso-stack.html` | a two-colour riso zine taken apart on a cutting mat under a desk lamp | a whole session told as pages; when Arya wants a screen recording more than a screenshot |

Mission Report and Neon Terminal overlap (both suit technical builds): use Mission Report when
the proof is numbers or a launch, Neon Terminal when the proof is the chat itself.

Axonometric and Riso Stack are the two 3D templates. Axonometric is CSS 3D (light, crisp, readable
legend); Riso Stack is WebGL with real lighting and a scroll that deals the pages onto the mat. Both
take exactly the parts their headers list, so the copy must be short.

Tie-break: read the last lines of `~/Documents/flex/log.md`. If the last two flexes used the
same template, choose the next-best fit instead, so the feed rotates.

## Filling a template

1. Copy the file to `~/Documents/flex/YYYY-MM-DD-<slug>/index.html`.
2. Read its header comment: it lists the commitment, the slots and what may vary.
3. Replace every `SLOT` with the story from SKILL.md step 3. Some slots live in the script
   (`CHAT`, `STEPS`, `STATIONS`), not in the markup. Riso Stack keeps all of its copy in the
   `CONTENT` object, because the text is printed into the sheets with canvas 2D.
4. Delete `OPTIONAL` sections the story doesn't need, then re-number the section labels
   (01/02…, roman numerals, or kanji 一二三, depending on the template). Axonometric always keeps
   its five parts (swap a part's content instead); Riso Stack drops a sheet when its key is deleted. Four sections is
   plenty; a strong flex can be hero + one proof section + outro.
5. Apply at most the variations the header allows (accent swap, mirrored layout). Nothing else.
6. Update the colophon line if it names fonts or ink counts that changed.

## What must not change

These come from arya-taste and are why the templates don't look AI-made:

- **Typography**: keep the named families. Never swap in Inter, Roboto, Arial, system-ui or
  Space Grotesk. Keep the scale jumps and the measure (body ≤ 70ch).
- **Colour**: every colour stays a custom property on `[data-world]`. One colour owns the page;
  accents stay sharp and rare. No purple gradients, no blue-to-teal.
- **Ground**: never plain white. The paper, grain and halftone layers stay.
- **Layout**: the asymmetry stays (5/7 splits, offset slips, vertical columns). Don't centre things.
- **Motion**: each template has one motion language (eased print registration, stepped zine
  cuts, restrained editorial reveals, mechanical boot, terminal decode and typing, mechanical
  assembly, paper dealt onto a mat). Don't mix them. Above-the-fold
  animation runs on a load timeline, not scroll triggers. `prefers-reduced-motion` keeps
  every element visible.

## Content limits that keep layouts intact

| Slot | Limit |
| --- | --- |
| Headline | 2–3 lines, ≤ 9 words total |
| Subline | one sentence, ≤ 30 words |
| Chat replay | 3–5 turns, each ≤ 35 words (trim; keep the turn that changed things) |
| Insight cards / strips / cells | 2–4 items, title ≤ 8 words, body ≤ 22 words |
| Numbers | 2–4, real, integers 0–99 (Showa tickets are 2-digit split-flap) |
| Steps / stations | 3–6, title ≤ 4 words, detail ≤ 6 words |
| Closing line | ≤ 10 words, last 2–3 words get the accent treatment |
| Axonometric / Riso Stack | stricter, per sheet: see the limits in each template's header |

## Japanese text (Showa Poster)

Only use Japanese you can stand behind. The template's header lists verified phrases; reuse
them. Never use rising-sun rays (stripes radiating from a red disc).

## Checklist before you open it

- [ ] Every SLOT replaced; no leftover sample text from the template's own example story
      (search for "3 messages in", "flex mode skill", "iPhone").
- [ ] Every number is true to the conversation.
- [ ] Nothing private left (client names, client money, emails, keys, internal paths).
- [ ] Section numbering is continuous after deletions.
- [ ] No console errors, no horizontal scroll (`scrollWidth <= clientWidth`), fonts resolve.
- [ ] `@aryaprada` is in the outro.
- [ ] 3D templates: scroll to the end and back; every part/sheet is readable when it faces the
      viewer, and no printed line runs off a sheet.
