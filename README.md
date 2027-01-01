<h1 align="center">Site Motion</h1>

<p align="center">
  <b>The movement between sections and pages that separates a cheap site from an expensive one.</b>
</p>

<p align="center">
  <a href="SKILL.md"><b>Read the skill</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="https://dhiranreddy.cyou">Portfolio</a>
</p>

<p align="center">
  <img alt="Claude skill" src="https://img.shields.io/badge/Claude-Skill-D97757">
  <img alt="Details: 7" src="https://img.shields.io/badge/Details-7-0a5c36">
  <img alt="Named_effects: 10" src="https://img.shields.io/badge/Named_effects-10-0a5c36">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-000">
</p>

---

## What it does

A cheap site and an expensive one often have the same sections. The difference is how one thing leads to the next. This skill has Claude scroll the real page, choose a small motion budget tied to the subject, and build it in CSS first, so the page still reads perfectly without it.

> By **Dhiran Reddy**.

## Before and after

![The project section of a portfolio, scrolled side by side. Before: four small tiles in a grid. After: large sheets that stack over each other, and a project title that travels to its own page.](examples/before-after.gif)

My own [portfolio](https://dhiranreddy.cyou), changed with this skill. The right side is what is live now.

- **One signature move.** Four small tiles became large sheets that slide over each other.
- **Pages connect.** Opening a case study carries its title across to the new page, and back again.
- **Less motion overall.** More than 40 blocks used the same fade and stayed blank until scrolled to. All of those fades are gone.
- **It gives way when it should.** Sheets do not stack on phones or short windows, and nothing moves with reduced motion on.

## What it covers

| Area | Included |
|---|---|
| **Section transitions** | Stack, tilted sheet, curved edge, blocks, colour change |
| **Page transitions** | Smooth links between pages, a photo that travels, no loading curtains |
| **Scroll** | Parallax, things that move because of where you are, never taking over the scroll |
| **Cursor** | Previews and labels, with touch and keyboard equivalents |
| **Media showcase** | Side column, ring, grow to full, drag row |
| **Ten named effects** | Parallax layers, scroll video, link preview, rising lines, hero zoom, circle reveal, film grain, curved text, logo menu, sticky titles |
| **Safety** | Reduced motion, Firefox, short screens, scripts off |

## Install

**Claude Code, for all your projects**

```bash
git clone https://github.com/DhiranReddy/site-motion ~/.claude/skills/site-motion
```

**With the skills CLI**

```bash
npx skills add DhiranReddy/site-motion
```

**Claude app:** download this repo as a ZIP and upload it where you manage your skills.

## Use it

Ask in plain words:

- "This page feels flat, make it feel expensive"
- "Add a transition between my pages"
- "Give my project photos a proper showcase"

## Limits

It cannot rescue weak content or missing photos. Some effects do not run in Firefox yet, where visitors see the finished layout without movement. For buttons, menus and small controls, use Premium Interactions.

## More skills

[Design Polish](https://github.com/DhiranReddy/design-polish) ·
[Production Ready](https://github.com/DhiranReddy/production-ready) ·
[Site Legal Check](https://github.com/DhiranReddy/site-legal-check) ·
[Premium Interactions](https://github.com/DhiranReddy/premium-interactions) ·
[Immersive Storefront](https://github.com/DhiranReddy/immersive-storefront) ·
[Remove AI Tells](https://github.com/DhiranReddy/remove-ai-tells) ·
[Design Translator](https://github.com/DhiranReddy/design-translator) ·
[SEO Launch](https://github.com/DhiranReddy/seo-launch) ·
[UI Library Picker](https://github.com/DhiranReddy/ui-library-picker) ·
[Archive Film](https://github.com/DhiranReddy/archive-film) ·
[Animation Toolkit](https://github.com/DhiranReddy/animation-toolkit)

## License

[MIT](LICENSE) © 2026 Dhiran Reddy
