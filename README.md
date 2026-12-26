# skills

Reusable design and engineering skills for Claude Code, Codex, and other AI coding agents.

## Install

Install every skill in this repo:

```bash
npx skills add MuhammadShahzeb123/skills
```

Install a single skill:

```bash
npx skills add MuhammadShahzeb123/skills --skill no-ai-design-slop
```

Or copy a skill folder by hand into your agent's skills directory, for example `~/.claude/skills/<skill-name>/` for Claude Code.

## Skills

| Skill | What it does |
| --- | --- |
| [`no-ai-design-slop`](skills/no-ai-design-slop/SKILL.md) | Design rules that keep generated UI and marketing pages away from common AI design-slop patterns. |
| [`ux-ui-craft-details`](skills/ux-ui-craft-details/SKILL.md) | 25 UX/UI micro-interaction and polish details (safe triangle, concentric corners, tabular nums, optimistic UI, motion craft). |
| [`affectui`](skills/affectui/SKILL.md) | Use affectUI's React components and screens for AI products. |
| [`arc`](skills/arc/SKILL.md) | Build and review React interfaces with the Arc UI library (uiarc.dev). |
| [`beui`](skills/beui/SKILL.md) | Pick and install beUI animated React components through its public MCP or shadcn registry. |
| [`boardui`](skills/boardui/SKILL.md) | Build dashboards and agentic interfaces with BoardUI (React + Tailwind CSS v4). |
| [`libraries-dev`](skills/libraries-dev/SKILL.md) | Use the Libraries.dev UI effect libraries and on-device models correctly. |
| [`transitions-dev`](skills/transitions-dev/SKILL.md) | Production-ready CSS transitions for web apps. |
| [`evilcharts`](skills/evilcharts/SKILL.md) | Add and customize EvilCharts chart components in shadcn/ui and Recharts projects. |
| [`kobra-design-eng`](skills/kobra-design-eng/SKILL.md) | Kobra design engineering: motion, states, typography, surfaces, gestures, and review. |
| [`design-system-migration`](skills/design-system-migration/SKILL.md) | Move an existing component library over to Kobra, one screen at a time. |
| [`ui-sound-design`](skills/ui-sound-design/SKILL.md) | Design and wire the sound layer of an interface (Kobra). |

## Layout

Each skill lives in its own folder under `skills/`, with a `SKILL.md` and any reference or asset files it needs:

```
skills/
  <skill-name>/
    SKILL.md
    ...
```

## Credits and licenses

The UI library skills come from their respective projects (affectUI, Arc UI, beUI, BoardUI, Libraries.dev, Transitions.dev, EvilCharts, Kobra) and remain under those projects' own terms. See, for example, [`skills/transitions-dev/LICENSE.txt`](skills/transitions-dev/LICENSE.txt).
