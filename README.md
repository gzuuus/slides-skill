# Slides Skill Repository

This repository contains reusable presentation-making skills, references, and assets for building polished slide decks.

The main skill currently included is [`slides-skill`](skills/slides-skill/SKILL.md), a reusable skill for generating **single-file HTML slide decks** with vanilla HTML, CSS, and JavaScript.

## Installation

To use the skill, simply copy the [`skills/slides-skill`](skills/slides-skill) directory into your project and start using the skill.

You can also use `skills` cli
```bash
npx skills add https://github.com/gzuuus/slides-skill
```

## Purpose

The goal of this repository is to capture presentation design and storytelling patterns as reusable skills instead of recreating them from scratch for every new talk.

The current approach is optimized for:
- portable slide decks
- no build step
- no framework dependency
- no external font dependency
- strong narrative structure
- high-signal visual communication

## Design principles

The skill system in this repository emphasizes:
- thesis-driven decks instead of generic slide dumps
- slide roles instead of fixed templates
- strong openings and memorable closings
- honest limitations and tradeoff framing when relevant
- system font stacks instead of Google Fonts
- simple, inspectable vanilla code that can be edited later

## Default output philosophy

Unless explicitly requested otherwise, slide skills in this repository should prefer:
- one HTML file
- inline CSS
- inline JavaScript
- local portability
- easy sharing and archiving

This makes the output easy to move around, present locally, and version directly.

## Future direction

This repository can expand with more presentation-related skills, themes, references, evaluation sets, and packaging workflows over time.

The current foundation is centered on [`slides-skill`](skills/slides-skill/SKILL.md), which serves as the baseline implementation and quality bar for future additions.
