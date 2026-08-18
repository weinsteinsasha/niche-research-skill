# niche-research — a Claude Code skill

Controlled, verifiable methodology for researching a business niche or startup idea: saved evidence trail, source trust-rating, claim taxonomy (FACT/INFERENCE/ASSUMPTION/ESTIMATE/HYPOTHESIS), a mandatory Red Team pass against confirmation bias, entry-wedge analysis with killing tests, and a PDF report.

Battle-tested on dozens of real idea evaluations; powers the research pipeline behind [idea.citf.cy](https://idea.citf.cy).

## Install

```bash
git clone https://github.com/weinsteinsasha/niche-research-skill.git ~/.claude/skills/niche-research
```

(or clone into a project's `.claude/skills/` to scope it to one repo)

Then in Claude Code: `/niche-research <your idea>` — or just ask "research this idea: …".

## Update

```bash
cd ~/.claude/skills/niche-research && git pull
```

## Files

- `SKILL.md` — the whole methodology (single file, deliberately).
- `VERSION.md` — versioned changelog of the methodology; changes land here, never as silent edits.

v1.1 incorporates ideas from Artem Kozlov's `feasibility` engine (claim taxonomy, "insufficient evidence" verdict, pre-set kill criteria, outcome→learning loop).
