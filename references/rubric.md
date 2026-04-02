# Picasso Rubric

Use this rubric to classify each major feature, subsystem, or product branch as `Keep`, `Cut`, or `Consolidate`.

## Decision tests

### 1. Core dependency

Ask:

- Does the primary user flow break without this?
- Is it part of the smallest honest explanation of the product?
- Would removing it make the product fail at its main job?

Interpretation:

- Strong yes -> lean toward `Keep`
- Partial yes -> consider `Consolidate`
- No -> likely `Cut`

### 2. Usage evidence

Ask:

- Is there direct evidence that users rely on this now?
- Is it actively referenced in docs, tests, onboarding, or the default flow?
- Is it a real workflow rather than a speculative capability?

Interpretation:

- Strong evidence -> can justify `Keep`
- Weak or outdated evidence -> lean toward `Cut`

Absence of evidence is not proof of value. Existing code is not evidence.

### 3. Narrative coherence

Ask:

- Does this make the product easier to explain in one sentence?
- Does it sharpen the product story or blur it?
- Does it create a second product hiding inside the first?

Interpretation:

- Sharpens the story -> supports `Keep`
- Blurs the story -> lean toward `Cut` or `Consolidate`

### 4. Maintenance drag

Ask:

- How many files, routes, tables, jobs, pages, or integrations does this add?
- Does it impose ongoing testing, auth, moderation, or reliability burden?
- Does it create more edge cases than value?

Interpretation:

- Low drag -> easier to justify
- High drag -> requires very strong reason to keep

### 5. Replacement path

Ask:

- Can an existing primitive cover the same need cheaply?
- Can the behavior be folded into a simpler surface?
- Is there a lower-surface-area version that preserves the important value?

Interpretation:

- Clean replacement exists -> prefer `Consolidate`
- No replacement needed and not core -> prefer `Cut`

## Disposition rules

### Keep

Use `Keep` when most of the following are true:

- directly supports the primary flow
- has clear evidence of current value
- improves the product story
- has acceptable maintenance cost
- cannot be replaced by a simpler primitive without meaningful loss

### Cut

Use `Cut` when most of the following are true:

- not required for the core loop
- little or no evidence of present value
- weakens the product story
- adds substantial maintenance drag
- does not need a replacement

Default to `Cut` when the feature is non-core and evidence is weak.

### Consolidate

Use `Consolidate` when the underlying need is real but the current implementation is too large.

Common consolidation patterns:

- replace a full feature with a simpler API or UI affordance
- merge duplicate routes into one primitive
- compute data on the fly instead of persisting a separate subsystem
- move niche workflows into docs or examples instead of product surface

## Protected categories

Be cautious before cutting:

- auth and access control
- transport and messaging primitives
- safety, moderation, and rate limiting
- storage required for the core product
- observability needed to keep the core reliable

These can still be simplified, but only with an explicit explanation of how the core remains functional and safe.

## Smells that usually indicate a cut candidate

- feature exists mainly because it was interesting to build
- feature has its own page, routes, schema, and background job but weak connection to the core
- feature appears in old plans or docs more than in current usage
- feature creates a parallel product narrative
- feature requires ongoing maintenance for edge cases no one cares about

## Final check

Before finalizing decisions, verify:

- the core product statement still works after the proposed cuts
- every `Keep` has a defensible reason
- every `Consolidate` describes the smaller replacement
- every `Cut` avoids leaving orphaned user promises unaddressed
