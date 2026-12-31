---
name: code-shape
description: Write, review, or refactor code without slop — one identifier per concept, guard clauses instead of if-pyramids, never swallow errors, maps over if-chains, small named helpers. Use on any coding task, when reviewing a diff, or before declaring a non-trivial change done.
---

# Code Shape — No Slop

Sloppy shape is a correctness risk. This is a standing rule, not a style preference.

## Rules

- **One identifier per concept.** If a value can be derived from another, pick one and stick to it. Parse it once at the boundary into a named, typed value and pass that. Never carry two identifiers and reconcile them later.
- **No if-pyramids.** Use guard clauses and early returns. If a function needs more than two levels of nesting, extract a named helper or a lookup table. A function should read like a sentence.
- **Never swallow an error to keep going.** Distinguish "not found" (a valid fallback) from "failed" (stop and return). An `if err == nil { … }` followed by a fallback on *any* error is a bug.
- **Map, don't chain.** When a value selects behaviour, use a map/table or a switch, not a ladder of `if`s.
- **Small named helpers over comments.** If a block needs a paragraph to explain it, name it and move it.
- **A slop pass is part of the change.** Before declaring a non-trivial change done, re-read the new code for nested branches, duplicated sources of truth, swallowed or ignored errors, silent fallbacks, repeated mapping, long parameter lists, and names that hide time units or ownership. Fix what you find; if something stays, say why.
- If you cannot explain the shape of a function in one sentence, it is not done.

## What it does NOT mean

- Don't simplify away input validation, error handling that prevents data loss, security, or anything explicitly requested.
- Don't refactor unrelated code while you're in there.
