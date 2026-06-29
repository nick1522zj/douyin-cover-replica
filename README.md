# Douyin Cover Replica Skill

A Codex skill for recreating high-impact Douyin and Xiaohongshu cover images from a reference cover, while keeping the workflow controlled, step-by-step, and user-confirmed.

## What This Skill Does

This skill helps Codex:

- Analyze a reference cover style before making anything
- Confirm the remake strength with the user
- Lock the user-provided portrait or base image as the only person source
- Extract and split short, high-click Chinese cover titles
- Confirm extra elements before adding them
- Generate the final cover with the image2 model
- Save final outputs into a clear project folder

## Best For

- Douyin cover replication
- Xiaohongshu-style cover remakes
- AI tutorial covers
- Workplace/legal/labor-risk short video covers
- Batch refreshing old cover styles
- Keeping portrait identity consistent while changing cover topics

## Workflow

The skill follows a strict confirmation flow:

1. Confirm the reference image
2. Analyze the visual style
3. Ask how closely to replicate the reference
4. Confirm the portrait/base image
5. Confirm title wording and line breaks
6. Confirm extra elements
7. Confirm output location
8. Generate with image2 only

## Key Rules

- The final cover must be generated with the image2 model.
- Do not use scripts, Pillow, HTML/CSS, SVG, or pure code to compose the final cover.
- Do not replace the user-specified person.
- Do not add unconfirmed text, labels, badges, or decorative copy.
- Ask one question at a time.
- If the user requests a change, confirm that change before asking the next question.

## Install

Clone or copy this repository into your Codex skills folder:

```bash
~/.codex/skills/douyin-cover-replica

Recommended install command:

```bash
git clone https://github.com/nick1522zj/douyin-cover-replica.git ~/.codex/skills/douyin-cover-replica
```

Expected structure:

```text
douyin-cover-replica/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## Usage

Example prompt:

```text
Use $douyin-cover-replica to recreate this Douyin cover style with this new portrait and title.
```

## Repository

https://github.com/nick1522zj/douyin-cover-replica
