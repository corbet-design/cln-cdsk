# cdsk: design, keynotes

**The design of a performance on a timeline.** What happens on stage or screen and in which order: outline, story, deck, motion, sound, and voice at their moments.

| | |
|---|---|
| Family | design (`cds`, content design system): what lasts and what generators draw from |
| Letter | `k`, keynotes |
| Belongs here | `essence` (character, signature, never), whole-show cast, runtime, framing, speaker place, visual channel, advance mode, turn style, prompting, audience turns, and the ordered parts of a performance |
| Composes | designs from neighbouring categories, referred to and never copied: outlines (`cdso`), stories (`cdss`), decks (`cdsd`), motion (`cdsm`), sound (`cdsz`), voices (`cdsv`), tone (`cdst`) |
| Serves | keynote generators (`cgsk`) and live presentations (`cst`) |
| Does not belong here | structural outlines without stage timing (`cdso`); plot and story content (`cdss`); slide looks and text density (`cdsd`); shared visual base (`cdsl`); motion curves (`cdsm`); sound design (`cdsz`); voices (`cdsv`); tone (`cdst`); one specific talk made for one occasion (`cgsk`, `cst`) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided for the whole keynote and each part |
| [guide.md](guide.md) | how to describe a keynote well, mix entries, pair with neighbours, and where the form comes from |
| [entries/](entries/README.md) | one folder per entry (`entry.toml`, `words.md`, `examples/`, and sublevels) |
| [shared/](shared/README.md) | descriptions that combine with any entry (`entry + shared`) |

The layout and feedback loop follow `cds/docs/CONCEPT.md`, `cds/docs/LAYOUT.md`, and `cds/docs/LOOP.md`; generator loading lives in `cdsa/LOADING.md`.

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
