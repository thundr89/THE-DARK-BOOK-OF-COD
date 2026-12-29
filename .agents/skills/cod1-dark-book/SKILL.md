---
name: cod1-dark-book
description: Consult or maintain THE DARK BOOK OF COD for Call of Duty (2003) v1.5 SP and MP. Use for CoD1 GSC semantics, asset and entity audits, hxcod_sp or hxcod regressions, playtest traces, and recovering earlier hypotheses after a handoff. Excludes later CoD titles.
---

# CoD1 Dark Book

## Find the book

Use the checkout the user selected. Otherwise resolve this skill directory through any symbolic link or junction and look three levels up for `COD/README.md`. A repository copy lives under `.agents/skills/cod1-dark-book`. If installed separately, check the current workspace roots and any checkout identified by the project. Verify the title and the language directories before using a match. Keep the book checkout distinct from the engine worktree and the running build.

If unavailable, continue with accessible primary evidence. Identify unavailable references and ask for the book location only if the task depends on it. Do not invent a local path, scan unrelated drives or silently fetch a different edition.

## Recover prior findings first

Read the book's root README for scope and `COD/README.md` for the index. Use `COD/hu` or `COD/en` according to the reader's language. Paths below are relative to that language directory. Treat the two translations as one source.

- For debugging, consult `00-overview/debugging-workflow.md`. Search `03-traps/` for the symptom, map, entity class, helper and native names. Check the project's own evidence ledgers when available.
- For SP sequences, open `03-traps/sp-event-and-movement-cases.md`. Follow E01–E02 for event gates and objectives, N01–N03 for stance, collision and navigation, A01 for traversal, C01 for hits and physical bodies, H01 for HUD and saves, W01 for comparing runs. Follow cross-references across subsystems.
- For GSC, pair `01-gsc/sp-reference.md` or `01-gsc/mp-reference.md` with `01-gsc/shared-api.md` and, for VM behavior, `01-gsc/language-and-modifiers.md`. For data, select the relevant chapter under `02-formats/` using the index.
- After a context reset, recover the last confirmed transition, earlier explanations, counterexamples and outstanding test before proposing new work. If the task is a review, keep it read-only unless edits were requested.

## Test the explanation

Start with the map script and follow its calls into helpers, entity data and engine operations. Distinguish the requested behavior, the observed behavior in a particular build and the proposed explanation. Check receiver, argument types and all observed arities, including zero arguments. A registered native or a successful link alone establishes no gameplay effect.

For an event, locate every relevant writer and consumer. Check alternate starts, persistent flags, direct notifications, polling, cancellation and spatial conditions. Trace the first dependent side effect. A notification with no listeners can be harmless when a later reader checks a stored flag.

For example, if Burnville objective 2 appears, use E02 to check the branch and Foley's actual destination. If the goal was issued, compare successive first hops and actual positions using N03. A repeated partial route can explain a missing arrival even when every search returns success.

Separate runs by map initialization and build. Capture the loaded module identity, start mode, trace start, actor and goal or wait instance where available. Compare the earliest divergence across runs. Keep alternative causes open when an earlier event was outside the recording window.

Use a control that would fail if the claimed behavior were absent. For a save test, choose a state a fresh start cannot recreate. For a shared fix, check a different map or call site and the affected VM profiles where available. Report untested cases explicitly.

## Preserve the result

In the answer or requested handoff, cite the relevant book IDs and relative primary source locations. State what was already known, what the new evidence changes, what remains uncertain and the smallest discriminating check. Keep stock script facts, measurements, implementation choices and hypotheses distinct.

When asked to maintain the book, update both language editions with matching stable IDs and links. Extend an existing case when it covers the same mechanism. Keep superseded claims only when useful and permitted, clearly marking the deciding evidence. Respect editorial exclusions. Use stock data and playtest evidence within the book's methodology. Keep private paths, local deployment details and project-specific policy out of published examples. Check links, bilingual ID parity and the diff before reporting.
