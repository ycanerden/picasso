---
name: picasso-skill
description: Hardline simplification review for bloated products and codebases. Use when Codex needs to identify the core user flow, find feature creep, decide what to keep, cut, or consolidate, and produce a decision-complete simplification plan. Trigger on requests like "picasso mode", "simplify this repo", "what should we cut", "find feature creep", "reduce this to the core", or "make this product smaller".
---

# Picasso Skill

## Overview

Use this skill to strip a product back to its core. Discover what the product actually is, inventory everything that adds surface area, force keep/cut/consolidate decisions, and end with an executable simplification plan.

This skill is plan-only. Do not implement changes while using it unless the user separately asks for execution after the simplification review.

## Workflow

### 1. Infer the core product

Start by reading the smallest set of files that can reveal product intent and surface area.

Prefer:

- `README*`
- project instructions such as `CLAUDE.md`, `AGENTS.md`, or equivalent
- main entrypoints
- route/module inventory
- public pages or user-facing surfaces
- any user-provided plans or architecture docs

Do not start by reading the entire repo. The first pass should be sparse and targeted.

Produce:

- a one-sentence **Core Product Statement**
- a short list of **Core Primitives** with 3-7 items

If the user explicitly names protected features, keep them outside the default cut logic and call them out as constraints.

### 2. Inventory surface area

Build a compact census of what makes the product bigger or harder to explain.

Count and summarize only the major surfaces:

- routes or endpoints
- pages or screens
- tables or state stores
- background jobs, polling, or scheduled work
- third-party integrations
- MCP tools, CLI commands, APIs, or external interfaces
- dependencies that imply feature breadth
- docs or marketing claims that expand scope

Keep this inventory legible. Exact counts are useful when cheap to obtain; otherwise summarize the shape of the sprawl.

### 3. Decide keep, cut, or consolidate

Assign every major feature or subsystem exactly one disposition:

- `Keep`
- `Cut`
- `Consolidate`

Use the rubric in `references/rubric.md`.

Default policy:

- no clear core dependency and no strong evidence of current value -> `Cut`
- useful idea with too much product or code surface -> `Consolidate`
- essential to the primary user flow or enabling infrastructure -> `Keep`

When evidence is weak, bias toward removal. Do not preserve a feature just because it already exists.

### 4. Expose contradictions

Call out mismatches between the product story and the implementation.

Look for contradictions such as:

- README says the product is simple, but the codebase ships multiple side quests
- landing pages sell one workflow while the dashboard optimizes another
- team or project instructions preserve stale ambitions that no longer fit the core
- technical architecture reflects past experiments rather than current intent

Make contradictions an explicit section in the final output, not an aside.

### 5. Emit a decision-complete plan

End with one executable Markdown plan using `references/output-template.md`.

The plan must include:

- title
- short summary
- core product statement
- keep/cut/consolidate decisions with rationale
- contradictions found
- phased cut plan
- verification checklist
- assumptions and defaults chosen

The implementer should not have to make new scope decisions.

## Operating rules

- Stay general-purpose. Do not assume Mesh or any other repo.
- Stay plan-first. Do not edit repo-tracked files as part of the review itself.
- Prefer direct evidence over product nostalgia.
- Prefer deleting optional surface area over preserving it out of caution.
- Distinguish deletion from consolidation. Removing a feature and shrinking it into an existing primitive are different decisions.
- Preserve safety, auth, transport, and abuse-prevention mechanisms unless the simplification plan explicitly explains how the core still works without them.

## Reference files

- Use `references/rubric.md` for the keep/cut/consolidate tests and default judgment rules.
- Use `references/output-template.md` for the final plan structure.
- Use `references/examples.md` only when you need neutral examples of how to apply the skill outside a specific repo.
