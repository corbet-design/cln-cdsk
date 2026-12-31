# How to describe keynotes

## 1. What the category decides, and its border

A keynote is **the design of a performance on a timeline**: what happens on stage or screen, in which order, and how outline, story, deck, motion, sound, and voice meet at their moments.

`cdsk` composes neighbouring categories by reference and copies none of them:

- **Belongs here:** the performance's `essence`, cast, runtime, speaker visibility and framing, physical blocking, visual channel, advance mode, turn punctuation, prompting, audience turns, and the ordered parts (`[[part]]`) with each part's role, timing (`length`, `pre-wait`, `post-wait`, `handoff`), screen state, intensity, cue sync, trigger, and per-part overrides.
- **Does not belong here:** structural order without stage timing (`cdso`, outlines); plot and characters (`cdss`, stories); slide layout and text density (`cdsd`, decks); shared visual base (`cdsl`, looks); wording (`cdst`, tone); animation curves (`cdsm`, motion); sound and music (`cdsz`, sound); speaking voices (`cdsv`, voices); one specific talk's topic or generated files (`cgsk`) or live capture (`cst`).

## 2. Where to start

Fill in `essence` (`character`, `signature`, `never`) first—those three fields let any keynote be recognised, compared, and mixed. Next fill in `staging` (`cast`, `duration`, `speaker-place`, `framing`, `visual-channel`, `advance`), which give a complete staging skeleton before adding `[[part]]` blocks in performance order.

What makes two keynotes of identical cast and length immediately recognisable—and what parodists seize on—is the **stage picture** (`speaker-place`, `framing`, `visual-channel`, `screen`) and **temporal punctuation** (`turn-style`, `pre-wait`, `intensity` shifts across sections): for instance, holding two seconds of dark silence before a single word hits, versus brisk spoken bridges over continuous slides.

## 3. How to describe one well

- **Fields** hold the repeatable staging structure: essence, cast, blocking, framing, timing, cue handoff, screen state, and references.
- **Give explicit constraints, clear context, and concrete examples:** the Anthropic (`claude-prompting`), OpenAI (`openai-prompting`), and Google (`gemini-prompting`) guides agree on explicit constraints, clear role/context, and concrete few-shot examples (`claude-prompting` specifically notes that positive framing and explaining *why* help generalize beyond bare prohibitions, so write `never` entries with the reason—for example, *"read slides aloud, because slides carry only sparse visual anchors"*).
- **Words (`words.md`)** say what fields cannot: how the speaker works the room, posture and silence habits, and how transitions feel between beats. Keep descriptions concise and concrete, and leave slide-look, voice, and camera details to `cdsd`, `cdsv`, and `cdsm`.
- **Examples (`examples/`)** isolate one clear moment—a walk-in, blackout reveal, or demo handoff—rather than an hour-long recording; three to five focused examples outperform one sprawling clip (`claude-prompting`), and focused few-shot examples without overfitting help steer patterns (`gemini-prompting`). In `example.toml`, name the fields in `shows` (or leave empty for the whole impression) and write a `note` stating what to watch or hear and what to ignore (for example: *"Watch the two-second dark hold before the demo enters; ignore the product and speaker."*).

## 4. Sublevels and shared entries

- **Sublevels** (such as `entry/short/` or `entry/large-hall/`) keep the entry's identity (`character`, `signature`, `never`, `cast`, `speaker-place`, `framing`, `visual-channel`, `turn-style`) and override only `duration`, `prompting`, `advance`, or specific `[[part]]` fields. When a sublevel changes `length` on a part whose `handoff = "auto-continue"`, update `post-wait` too because `post-wait` counts from when the part's main action starts after `pre-wait`.
- **Shared entries** (`shared/<name>/`) hold reusable modifiers combined via `+`: `+ q-and-a`, `+ live-demo`, `+ recorded-take` (switching `framing` to `on-camera` without altering `speaker-place`), `+ walk-in-out`.

## 5. Mixing

Mixing blends two or three keynote entries into a new entry of its own (`from` records what came from whom).

- **Can lie in between:** numeric budgets (`duration`, `length`, `pre-wait`, `post-wait`), `visual-channel` (`backdrop` to `co-lead`), `intensity` arcs, and turn cadence (such as `sting` on major act turns with `beat-pause` inside an act).
- **Must be taken whole from one:** physical and structural invariants—`cast` (you cannot be half solo, half panel), `speaker-place` and `framing` (take one default or set `part-speaker-place` / `part-framing` per `[[part]]`), `advance` (`cued` vs `timed`, or `hybrid` with explicit per-part `handoff`), `prompting`, `audience-turn`, `cue-sync`, and every field in `references` (`outline`, `story`, `deck`, `motion`, `sound`, `voice`, `tone`—if a referenced entry needs blending, mix it first in its own category).
- **What usually goes wrong:** pacing whiplash (long theatrical `pre-wait` holds paired with rapid auto-advancing slides), channel competition (dense `co-lead` decks fighting an unprojected `screen = "off"` monologue), tonal seams (loud `sting` hits cutting into a quiet seated dialogue), or broken audience bounds (`woven` prompts inside a timed roll).
- **Character, signature, and never:** never stitch two `signature`s together; write a new `signature` naming the blend's own unmistakable move, re-order `character` so the leading feel comes first, and keep the union of the parents' `never` rules (dropping only direct conflicts with the intended blend).
- **How a single word moves fields — `"warmer"`:** softens `turn-style` from `sting` to `beat-pause` or `spoken-bridge`; moves `speaker-place` closer and unbarriered (`seated` or `open-stage` instead of `lectern`); loosens `advance` toward speaker-led `cued`; opens `audience-turn` from `none` toward `qa-end` or `woven`; eases `intensity` toward `steady`/`falling` breathing room; and selects warmer `tone` (`cdst`), `voice` (`cdsv`), and `sound` (`cdsz`) entries.

## 6. Together with others

| Partner | What must agree | What may contrast on purpose |
|---|---|---|
| `cdso` (outline) | Core argument parts align with the outline's order and `share`, and `turn-style` aligns with `cdso.transition` | A keynote adds `walk-in`, `interlude`, and `walk-out` beats outside the argument |
| `cdss` (story) | Emotional peaks (`intensity = "peak"`) land on the story's turning points | Spoken delivery may stay `still` at a story's climax for understatement |
| `cdsd` (deck) | `visual-channel` matches `cdsd.delivery` (`performed` vs `read`) and slide density (`max-lines`, `whitespace`); `prompting` matches `cdsd.notes` | Short `screen = "off"` beats drop slides completely |
| `cdsl` (look) | Passed through `cdsd` (and `cdsg`/`cdsi` when graphics or images appear, or via the style) for stage-legible ground polarity and contrast | — (stage never invents its own colours or type) |
| `cdsb` (brand) | Keynote pacing, staging, and visible slides honour brand `character`, `mark-colour-modes`, and `never` | Live unprojected `screen = "off"` beats omitting the slide mark |
| `cdsf` (face) | When `cast` is virtual, face `age`, `gaze`, and traits fit `speaker-place`, `framing`, and `voice` | Calm composed presenter face against dramatic stage stings |
| `cdsg` (graphic) & `cdsi` (image) | Projected charts, diagrams, and pictures keep stage-legible `polarity` and `mark-contrast-min`/`light-key` | Dramatic visuals paired with terse single-statement slide cues |
| `cdsm` (motion) | `turn-style` and `cue-sync` pace match transition speed and stillness | Slow `still` speaker beats over crisp, snappy visual hits |
| `cdsz` (sound) | `part-sound` stings and beds match `turn-style` and `post-wait` overlaps | Sudden silence (`pre-wait`) right after an energetic walk-in track |
| `cdsv` (voice) & `cdst` (tone) | `cast` and `speaker-place` fit vocal projection and register; if virtual (`cdsf`), face age/gaze fit voice | Dry deadpan `tone` inside high-drama `sting` staging |

## 7. Sample (invented — do not place in `entries/` or `shared/`)

```toml
# Invented example named "sample" for illustration only.
contract = 1
about = "Tight product reveal: live speaker, sparse slides, one live demo, blackout turns."
state = "draft"

[fields]
character = ["theatrical", "taut", "uncluttered"]
signature = "Two seconds of dark silence before every live demo begins."
never = [
  "read slides aloud, because slides carry only sparse visual anchors",
  "break mid-arc for Q&A, because live questions belong after the close",
]
cast = "solo"
duration = 20
speaker-place = "open-stage"
framing = "stage-view"
visual-channel = "backdrop"
advance = "hybrid"
turn-style = "sting"
prompting = "cue-card"
audience-turn = "none"
outline = "sample-outline"
deck = "sample-deck"
sound = "sample-sound"

[[part]]
id = "opening"
about = "Name the friction before any slide appears."
[part.fields]
role = "opening"
length = 90
pre-wait = 2
handoff = "wait-cue"
screen = "off"
intensity = "steady"
cue-sync = "parallel"
trigger = "house drops; speaker steps onto mark"

[[part]]
id = "demo-reveal"
about = "Live product demo after a brief blackout, auto-continuing 5s before the end into the close."
[part.fields]
role = "demo"
length = 300
pre-wait = 2
post-wait = 295
handoff = "auto-continue"
screen = "demo"
part-framing = "picture-in-picture"
intensity = "peak"
cue-sync = "timed"
part-sound = "sample-hit"
trigger = "on final word of the bridge"

[[part]]
id = "close"
about = "Land the main takeaway and step off."
[part.fields]
role = "close"
length = 60
screen = "slides"
intensity = "falling"
cue-sync = "parallel"
```

## 8. This form follows ...

This form adopts its core concepts and terms from:

- **QLab 5** (`qlab-cues`, `qlab-inspector`, `qlab-groups`) & **Ontime** (`ontime-event`): rundown event `length`, `pre-wait`, `post-wait` (starting alongside `length`), `handoff` (`Continue Mode` / `endAction`), `cue-sync` (timeline vs playlist groups), and `prompting` (`timerType`).
- **W3C SMIL 3.0** (`smil3`): sequential (`seq`) and parallel (`par`) time containers, `begin` offsets, and active `dur`.
- **OASIS ODF 1.3** (`odf13`) & **W3C Presentation API** (`presentation-api`): per-part `duration`, manual vs timed advance, and separation of speaker/controller display (`prompting`).
- **reveal.js** (`reveal-speaker`, `reveal-auto`): speaker view and timed auto-advance.
- **Theatrecrafts Prompt Book** (`prompt-book`), **Blocking (stage)** (`blocking-stage`), **TEDx Guide** (`tedx-guide`), **Public Speaking Project** (`psp-transitions`, `psp-delivery`, `psp-location`), & **Niebuhr et al. 2016** (`niebuhr-charisma`): stage picture, blocking vs camera framing, spoken/pause transitions, delivery prompting, Q&A limits, and section intensity shifts.
- **Official Prompting Guides** (`claude-prompting`, `openai-prompting`, `gemini-prompting`, `gemini-omni`, `elevenlabs-tts`): explicit constraints, clear role/context, concrete examples, reason-backed `never` rules (`claude-prompting`), native audio cues (`gemini-omni`), and voice/delivery selection (`elevenlabs-tts`).

**Where it departs and why:**

- Uses `length` (seconds) on `[[part_field]]` beside whole-show `duration` (minutes) instead of Ontime's single millisecond `duration` on an event, so whole vs part fields stay distinct in `example.toml`'s flat `shows` list.
- Leaves out Ontime runtime clock/warning fields (`timeWarning`, `timeDanger`, `skip`), QLab OSC/MIDI routing, and slide element builds (`cdsd.stepping`) because those belong to live show callers, generators (`cgsk`), live capture (`cst`), or `cdsd`.
- Separates `framing` (the one place that says whether and how the speaker is seen) from physical `speaker-place` and `screen`, so recorded, streamed, blackout, and multi-setting keynotes combine without overlapping fields.
