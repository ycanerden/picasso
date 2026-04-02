# Output Template

Use this structure for the final simplification plan.

```md
# [Project] Simplification Plan

## Summary

- Core product statement: [one sentence]
- Simplification stance: [hardline core-only, or any user-imposed constraint]
- Main outcome: [what gets smaller and why]

## Core Primitives

- [primitive 1]
- [primitive 2]
- [primitive 3]

## Complexity Inventory

| Surface | Current shape | Simplification signal |
|---|---|---|
| Routes/endpoints | [count or summary] | [where complexity is concentrated] |
| Pages/screens | [count or summary] | [where complexity is concentrated] |
| Tables/state | [count or summary] | [where complexity is concentrated] |
| Jobs/background work | [count or summary] | [where complexity is concentrated] |
| Integrations/interfaces | [count or summary] | [where complexity is concentrated] |
| Dependencies | [count or summary] | [where complexity is concentrated] |

## Keep / Cut / Consolidate

| Area | Disposition | Why |
|---|---|---|
| [feature or subsystem] | Keep | [core dependency / evidence / story] |
| [feature or subsystem] | Cut | [non-core / weak evidence / high drag] |
| [feature or subsystem] | Consolidate | [real need, oversized implementation, smaller replacement] |

## Contradictions Found

- [product story says X, implementation does Y]
- [docs promise X, default flow optimizes Y]
- [legacy scope remains in code or instructions]

## Phased Cut Plan

### Phase 1: Zero-risk cleanup

- Remove [dead pages, unused deps, stale docs, inert routes]
- Verify [what still works]

### Phase 2: Self-contained removals

- Cut [feature group]
- Update [entrypoints, route registration, references]
- Verify [what still works]

### Phase 3: Consolidation

- Merge [oversized subsystem] into [smaller primitive]
- Remove duplicate abstractions
- Verify [what still works]

### Phase 4: UI and docs alignment

- Remove or simplify non-core surfaces
- Update docs and copy to match the smaller product
- Verify [what still works]

## Important Interface Changes

- [public API, CLI, MCP tool, route, schema, or config change]
- [public API, CLI, MCP tool, route, schema, or config change]

## Verification Checklist

- [ ] Server/app starts cleanly
- [ ] Main user flow works end-to-end
- [ ] Only kept interfaces remain exposed
- [ ] Removed surfaces no longer appear in UI/docs/routes
- [ ] Tests covering the remaining core pass

## Assumptions And Defaults

- [default judgment used when evidence was missing]
- [protected feature set, if any]
- [scope exclusions]
```

## Notes

- Keep the plan decision-complete.
- Prefer explicit `Keep`, `Cut`, and `Consolidate` language over vague recommendations.
- If a feature is preserved only because the user protected it, say so explicitly.
