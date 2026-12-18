---
name: feature-graveyard
description: Find abandoned partial features, orphan settings, and disconnected UI in a codebase. Use for cleanup audits, product surface reviews, or when deciding whether unfinished functionality should be completed, removed, or documented.
---

# Feature Graveyard

Find evidence that a user-facing capability is incomplete, unreachable, or no longer connected. Audit only the requested area when one is named. Otherwise sample the repository systematically and report actionable findings without changing code.

## Workflow

1. **Set boundaries.** Read repository instructions and identify the product area, stack, and likely entry points. For broad audits, inventory routes, navigation, settings, feature flags, and TODO markers to choose a bounded sample.
2. **Trace each candidate.** Follow visible controls through handlers, state, APIs, persistence, and outcomes. Search references to the underlying setting or feature. Check routes, permissions, flags, tests, and current call sites before deciding it is disconnected.
3. **Classify with evidence.** Mark a candidate as partial, orphaned, disconnected, or inconclusive. A TODO alone is not proof. Cite the UI or setting and the missing or dead connection. Distinguish intentional hiding, deprecated surfaces, and unfinished work when repository evidence supports it.
4. **Assess user impact.** Explain what a user can see or attempt, where the journey stops, and the likely consequence. Prioritize reproducible dead ends and misleading controls above cosmetic inconsistencies.
5. **Recommend disposition.** For each finding, propose one next step: complete the missing path, remove the surface, hide it behind an intentional gate, or investigate further. Name a focused verification scenario.

## Report format

List findings from highest to lowest user impact. For each include:

- **Finding**: concise title and classification.
- **Evidence**: paths and symbols showing the exposed surface and the break or lack of references.
- **User impact**: what fails or misleads.
- **Next step**: one practical disposition and a focused check.

Close with **Coverage** that states the areas and search methods inspected. Do not claim repository-wide absence from a partial search. Avoid speculative cleanup, duplicate findings, and code changes unless implementation is explicitly requested.
