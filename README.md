# Marc's anti-slop

A skill for coding agents that removes what makes work look or sound machine-made. It has two parts, design (screens, layout, colour, motion, data) and copy (interface text, web copy, emails, posts, articles), with 73 rules, drawn before and after examples, wording in English and Spanish, and a script that finds the mechanical signs.

| Before | After |
| --- | --- |
| ![A crowded dashboard with a violet gradient, badges and boxes](docs/before.png) | ![The same screen: the kiln shelf by shelf, each piece a 3D render in its own glaze, and the heat curve](docs/after.png) |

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
python skills/anti-slop/scripts/antislop.py start
```

`start` asks GitHub whether your copy is the latest. It sends nothing about your project.

## Change a rule

Rules are in `skills/anti-slop/SKILL.md` and examples in `skills/anti-slop/examples/index.html`. Run the tests before sending a change:

```sh
python -m unittest discover -s tests
```

## Licence

[Apache-2.0](LICENSE). Credits are in [sources.md](skills/anti-slop/references/sources.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
