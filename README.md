# Marc's anti-slop

A design and writing skill for coding agents. It builds new screens and pages, and removes what makes existing ones look or sound machine-made. It has two parts, design (websites, apps, layout, colour, motion, charts, diagrams) and copy (interface text, web copy, emails, posts, articles), with 74 rules, before and after examples, wording in English and Spanish, and a script that finds the mechanical signs.

The same model with the same request, without the skill on the left and with it on the right. Nothing was touched up. Each request was one sentence, plus where to leave the file and that nobody could answer questions.

> Make a web page for my violin workshop, Casa Oriol.

![Left: a flat drawing of a violin on yellow. Right: a photo of a real violin under a very large name, with buttons that play each string](docs/violins.webp)

> Make a web page for my mountain hut, Refugi del Llop.

![Left: a simple drawing of a mountain shaped like a sleeping wolf. Right: a photo of a wolf's trail crossing blue snow beside the name](docs/hut.webp)

> Make a web page for my ice cream shop by the harbour, Gelats Mar.

![Left: a flat drawing of a cone with three scoops. Right: nine ice lollies on blue boards, each with the signal flag boats use for a letter, spelling Gelats Mar](docs/ice-cream.webp)

With a long and detailed request the model alone does much better, and the difference is smaller. We did nine more jobs that way:

| | Jobs |
| --- | --- |
| Better with the skill | Phone app, chart, slide, interface text |
| Tie | App screen, diagram, animation, email |
| Better without it | Brand page |

![The nine pairs: garden app, bakery, freezers slide, observatory, pool chart, repairs diagram, car park, documents for a flat and swimming school email](docs/pairs.webp)

These nine are in `skills/anti-slop/examples` and open in a browser without a network. The briefs, times and reasons are in [the ledger](skills/anti-slop/examples/ledger.md). Photos keep their own licences, listed in [sources.md](skills/anti-slop/references/sources.md).

## Install

Copy the folder `skills/anti-slop` into the skills folder of your agent. For Claude Code:

```sh
git clone https://github.com/marcmarti9/anti-slop
cp -r anti-slop/skills/anti-slop ~/.claude/skills/
```

[Agentit](https://github.com/marcmarti9/agentit) already includes it.

## Use

Ask your agent: "use anti-slop on this screen" or "on this text". It decides first what kind of thing it is: a tool is cleaned up, a brand page keeps its shapes, colour and movement. Then it tells you the few things worth changing.

The script also works alone. It needs Python 3.10 or later, and Chrome, Edge or Chromium for the pictures:

```sh
python skills/anti-slop/scripts/antislop.py check src/
python skills/anti-slop/scripts/antislop.py check email.md
python skills/anti-slop/scripts/antislop.py check --brand site/
python skills/anti-slop/scripts/antislop.py tools
python skills/anti-slop/scripts/antislop.py start
```

`start` asks GitHub whether your copy is the latest. It sends nothing about your project.

## Change a rule

Rules are in `skills/anti-slop/SKILL.md` and examples in `skills/anti-slop/examples/index.html`. Run the tests before sending a change:

```sh
python -m unittest discover -s tests
```

## Where it comes from

Written after reading these, with their guidance chosen, merged and changed: [Unslop](https://github.com/heydamir/unslop), [stop-slop](https://github.com/hardikpandya/stop-slop), [humanizer](https://github.com/blader/humanizer), [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill), [hallmark](https://github.com/Nutlope/hallmark), [taste-skill](https://github.com/Leonxlnx/taste-skill), [imagegen-skills](https://github.com/Leonxlnx/imagegen-skills), [impeccable](https://github.com/pbakaus/impeccable), [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [appllama-skills](https://github.com/Appllama/appllama-skills), [diagram-design](https://github.com/cathrynlavery/diagram-design), [deslop-ui](https://github.com/gwevans/skills), [better-microcopy](https://github.com/rileycx/better-microcopy), unslop-ui by [Una Kravets](https://github.com/una/unslop-ui) and by [Felipe Basurto](https://github.com/felipebasurto/unslop-ui), [unslop-anything](https://github.com/erkamyaman/unslop-anything), [signs-of-ai-design](https://github.com/febbhav/signs-of-ai-design) and the videos of `@gkurttech`. What each one gave is in [sources.md](skills/anti-slop/references/sources.md).

## Licence

[Apache-2.0](LICENSE). Credits are in [sources.md](skills/anti-slop/references/sources.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
