# FAT Stack Skills Repository

This repo contains Agent Skills following the [agentskills.io](https://agentskills.io) specification.

## Structure

Each skill lives in `skills/<skill-name>/SKILL.md`.

## Skill Frontmatter Rules

- `name`: lowercase letters, numbers, and hyphens only — no special characters, max 64 chars
- `description`: max 1024 chars total, must start with "Use when..." — describes triggering conditions only, never summarizes the skill's workflow

## Before Editing Skills

Don't edit skill files without running them through Claude Code first to verify they load correctly. Skill descriptions in particular affect discoverability — a wrong description means the skill never gets used.
