---
name: flex-mode
description: >-
  Turn the current conversation into a flex-worthy, animated, interactive website (one local
  HTML file) that shows off what was built, decided or learned in the chat, ready for Arya to
  screen-capture for WhatsApp Status or X/Twitter. Always asks first which part of the
  conversation to highlight, then builds the page straight away. All page copy is in English.
  Use this whenever the user says "flex", "flex mode", "mode flexing", "flexing", "pamerin",
  "bikin flexing dari chat ini", "turn this chat into a visual", "make this conversation look
  cool", "showcase what we did", "buat konten dari percakapan ini", or asks for a cool animated
  page/visual recap of the session to post on WA Status, X, IG or LinkedIn, even if they don't
  name the skill. Not for ordinary landing pages, product sites or multi-chapter scroll stories
  (use paralaxxnyatu or arya-taste for those).
---

# Flex Mode

Turn this conversation into one local website that makes the work in it look as good as it
actually was. Arya opens the page, captures it (screenshot or screen recording from his phone)
and posts that to WA Status or X. The page itself is never hosted.

The value of a flex is **one sharp point, shown beautifully**. A page that says "look, I used AI"
is noise; a page that says "3 messages → a working tool" or "the AI talked me out of a bad idea"
is a story people stop for. Everything below serves that.

## The flow

### 1. Mine the conversation

Read the whole conversation (and any files it produced) and pull out candidate highlights.
Good candidates have a shape people understand instantly:

- **Before → after**: messy input became a clean result (a doc, a skill, a site, a plan).
- **A number**: time, messages, steps, files, money saved, options compared, all *real*.
- **A turn**: the moment the chat changed direction (a pushback, a reframe, a "wait, actually").
- **The artifact**: the thing that now exists and didn't an hour ago.
- **The method**: a reusable way of working that others could copy.

Pick the 3 strongest and make them distinct from each other (different angles, not three
wordings of one idea).

### 2. Ask: always, before anything else is built

Even if the user already hinted at a highlight, ask. That's the contract of this skill.

Use the `AskUserQuestion` tool: one question, "What should this flex highlight?", with the 3
candidates as options. Label = a short name (≤5 words); description = the headline you would
use plus the angle, so they can judge it at a glance. Their free-text "Other" answer covers
anything else. If the tool isn't available, ask in plain text with a numbered list and stop
until they answer.

Ask nothing else. Style, layout, colors and wording are your calls; they asked for speed.

### 3. Write the story (English)

Once they answer, write the copy before any code:

- **Headline**: ≤ 9 words, concrete, first person ("I", "we") where it fits.
- **Subline**: one sentence of context.
- **3–5 beats**: the sections of the page, each a single idea (setup → turn → proof → result).
- **One proof element**: a number, a replayed chat exchange, a before/after, a diagram.
- **Outro line** plus the signature `@aryaprada`.

Rules that keep it believable:
- Only facts from the conversation. Never invent metrics, timings or outcomes. If there's no
  real number, use a different proof element.
- Translate Indonesian quotes into natural English; keep their tone.
- Skip hype words: *game-changer, revolutionize, unlock, supercharge, seamless, magic, 10x*.
  Specific beats impressive.

**Redact before it goes public.** This page will be posted, and chats are full of private
detail. Replace client and third-party person names with roles ("a client", "a founder"),
drop clients' money figures, internal doc titles, emails, phone numbers, keys, private URLs and
file paths. Arya's own public brands and handle can stay. Don't ask about this; do it, and list
what you changed in the final message so he can put anything back.

### 4. Pick a template

The visuals come from Arya's design system (arya-taste), packaged as seven tested templates in
`templates/`. Read `references/templates.md` and pick the one that fits the *shape* of the
highlight:

- **Mission Report** (retro-futurism, 1979): builds, launches, systems, real numbers
- **Hazard Zine** (brutalist punk flyer): hot takes, pushback, decisions
- **Feature Spread** (editorial catalogue essay): lessons, reflections, a quotable line
- **Showa Poster** (1970s Japanese railway poster): journeys, routes, milestones
- **Neon Terminal** (phosphor-green terminal session): coding sessions, agents, "built in one chat"
- **Axonometric** (exploded Swiss technical drawing, CSS 3D): systems, stacks, "what's inside"
- **Riso Stack** (riso zine taken apart on a cutting mat, WebGL): a whole session as pages; the best screen recording

Don't run arya-taste's own three-question intake. The templates already made those choices,
and this skill asks only one question.

### 5. Fill the template

Copy the chosen file and replace its `SLOT`s with the story from step 3, following
`references/templates.md`: drop the `OPTIONAL` sections the story doesn't need, keep the
content within the limits listed there, and apply only the variations the template's header
allows. Don't restyle, swap fonts or add effects. The templates' animations, textures and
interactions are already tuned and tested, and the point is that every flex looks like Arya.

### 6. Save, open, check

- Save to `~/Documents/flex/YYYY-MM-DD-<slug>/index.html` (create folders as needed).
- Append one line to `~/Documents/flex/log.md`: `- YYYY-MM-DD · <slug> · <template> · <highlight>`.
- Open it: `open ~/Documents/flex/YYYY-MM-DD-<slug>/index.html`.
- If a browser tool is available, load the page, read console errors and take a screenshot;
  fix anything broken before replying. If a local file can't be loaded there, serve the folder
  on localhost first.

### 7. Reply

Short, in the user's language:
- The file path as a link.
- Which highlight and which template you used (one line).
- What you redacted.
- A capture tip if the page has a moment worth recording (e.g. "hover the cards, then scroll
  to the counter").
- Offer one tweak round ("want another template or headline?").
