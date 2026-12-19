# flex-mode

A Claude Code skill that turns the conversation you just had into an animated, interactive
website: one local HTML file you can screen-capture and post to WhatsApp Status, X or anywhere.

Say **"flex"** at the end of a session. Claude pulls three candidate highlights out of the
chat and asks which one to show. You answer, and it builds the page.

## How it works

1. **Mine**: reads the conversation for before → after moments, real numbers, turning points,
   artifacts and methods.
2. **Ask**: one question, every time: *what should this flex highlight?*
3. **Write**: an English story (headline, 3–5 beats, one proof element, closing line) using only
   facts from the chat. Client names, money, emails and keys get redacted automatically, and
   it tells you what it changed.
4. **Pick a template** that fits the shape of the highlight.
5. **Fill it**, save it to `~/Documents/flex/YYYY-MM-DD-<slug>/index.html`, and open it.

## Templates

Seven tested, self-contained templates. Each one is a fixed design choice (a real reference
object, a palette rule, named typefaces, a texture and its own way of moving), so posts look
like one series rather than random AI pages.

| Template | Reference | For |
| --- | --- | --- |
| `mission-report.html` | 1979 airbrushed sci-fi paperback × NASA debrief | builds, launches, numbers |
| `hazard-zine.html` | photocopied punk flyer on a construction hoarding | hot takes, pushback, decisions |
| `feature-spread.html` | exhibition-catalogue essay on uncoated stock | lessons, reflections |
| `showa-poster.html` | 1970s Japanese railway travel poster | journeys, routes, milestones |
| `neon-terminal.html` | a phosphor-green terminal session, replayed | coding sessions, agents, "built in one chat" |
| `axonometric.html` | exploded drawing from a 1960s Swiss service manual (CSS 3D) | systems, stacks, "what's inside" |
| `riso-stack.html` | two-colour riso zine taken apart on a cutting mat (WebGL) | a whole session as pages; best screen recording |

Open any file in `templates/` in a browser to see it with sample content.

## Install

```bash
git clone https://github.com/arya-wtf/flex-mode ~/.claude/skills/flex-mode
```

Then start a new Claude Code session and say "flex".

The skill signs every page as `@aryaprada`. Change the handle in `SKILL.md` and in the
templates' outro sections to use your own.

## Files

```
SKILL.md                  the workflow Claude follows
references/templates.md   choosing and filling templates, content limits, checklist
templates/*.html          the seven templates (no build step, no dependencies beyond Google Fonts;
                          riso-stack.html carries OGL inlined, Unlicense)
```
