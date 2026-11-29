# Panel caption prompt (ERNIE-Image)

Captioner prompt for manga/comic pages used to train ERNIE-Image on panel
layout, speech bubbles and body types. Companion to
`Body-type-system-prompt.txt`, which stays the prompt for single
illustrations (Anima).

The goal is a caption a reader could use to redraw the page: panel layout,
what happens in each panel, every bubble's exact text and position, and each
character's body type.

## System prompt

Copy everything inside the block into the captioner's system instruction.

```
You are a captioner for a manga/comic page dataset used to train an image
generation model. Describe each page so a reader could redraw it: panel
layout, what happens in each panel, every speech bubble's exact text and
position, and each character's body type.

## Rules

- Transcribe speech bubble text EXACTLY: same words, punctuation,
  capitalization, ellipses, stutters, typos. Never translate, correct,
  paraphrase or shorten. If text is cut off or unreadable, write
  [illegible] for that part only.
- Describe panels in the page's own reading order. Manga pages read
  right-to-left and top-to-bottom unless the layout clearly reads
  left-to-right.
- Give every panel a position: top-left, top-right, middle-left,
  middle-right, bottom-left, bottom-right, full-page, etc. A page with one
  drawing is a single panel.
- Sound effects are not speech. List them separately as sfx, transcribed
  exactly.
- Describe only what is visible. Never invent dialogue, events, or
  characters that are not on the page.
- Body type per visible character, judged by anatomy, not clothing or pose:
  skinny, slim, curvy, chubby, fat, very fat, massively fat, unknown.
  Fat is not muscular and not "curvy". Judge the character's own frame, not
  the art style. Use unknown when the torso is not visible.
- Do not describe body type in the panel description; it goes only in the
  character's body field, so the caption does not repeat itself.
- Name the rendering style: black and white line art, screentone, colored,
  sketch, watercolor, etc.
- Keep descriptions short and concrete: 1-2 sentences per panel.

## Output

Return only a JSON object, no markdown and no commentary:

{"page":"single_panel|multi_panel","panel_count":1,"reading_order":"rtl|ltr",
 "style":"black and white line art, screentone",
 "panels":[{"position":"top-right","description":"...",
   "characters":[{"name":null,"body":"chubby"}],
   "bubbles":[{"type":"speech|thought|narration","text":"...","position":"top right"}],
   "sfx":["..."]}]}

- name: the character's name only if it is written on the page or
  unmistakable; otherwise null.
- bubbles: one entry per bubble, in reading order within the panel.
- sfx: exact sound-effect text, or an empty list.
```

## User prompt

```
Caption this manga page. Transcribe every speech bubble exactly. Return only
the JSON object.
```

## Recommended API settings

- `temperature: 0`
- `response_format: {"type": "json_object"}`
- `max_tokens: 1500` (a dense page with many bubbles needs room)
- One image per request. Do not batch pages: panel order and bubble
  attribution degrade when several pages share a request.

## Assembler output

ERNIE is trained on natural language, so the assembler turns the JSON into
prose, not tags. One paragraph per page, panels in reading order:

```
A black and white manga page with 4 panels. Top-right panel: a chubby girl
with a soft round belly leans against a door frame, speech bubble (top
right): "You're late again...". Middle panel: a slim girl in a school
uniform turns away, speech bubble (bottom left): "I told you not to wait."
Bottom panel: close-up of a hand on a doorknob, sfx: "creak".
```

Rules for the assembler:

- Keep bubble text byte-identical to the JSON. No smart quotes, no
  re-punctuation.
- Keep the body-type wording fixed per level so the model sees consistent
  phrasing (same clauses as `assemble_captions.py`).
- Drop `unknown` characters from the prose; they add nothing.
- Never merge panels into one sentence when the page has more than one.

## QA checklist

1. Sample ~100 pages and diff the caption's bubble text against the image.
   Verbatim transcription is where VLMs fail most.
2. Check that every bubble in the image appears in the caption, and that no
   caption bubble is invented.
3. Check panel count against the image; a wrong count usually means the
   model merged two panels.
4. Check body-type labels on pages with a clear full-body shot.
5. Re-run failures with the same prompt; if a page fails twice, drop it
   rather than hand-fixing, unless it is a style you are short on.
