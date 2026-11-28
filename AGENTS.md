# AGENTS.md

This vault is also the git monorepo of the Peano project (see README.md for the stack/module/space architecture).

## Module `peano/`

- `peano/md/` — markdown notes with YAML frontmatter properties.
- `peano/base/peano.base` — Obsidian Bases file (core plugin `bases`, enabled in `.obsidian/core-plugins.json`): `filters`, `formulas`, `views`.

## Ontology convention: `class` vs `type`

- Class pages (`Entity`, `Actor`, `Company`, `Software`, `AI Model`, ...) use `class: "[[ParentClass]]"` = subclass-of. `Entity` is the root (no `class`).
- Instance pages (`Mistral AI`, `Mistral Vibe`, ...) use `type: "[[Class]]"` = instance-of (no `class`).
- Property names follow the `prop__subprop` convention (e.g. `wikipedia__cd`, `class__path`).

## The `class__path` formula (peano/base/peano.base)

- Defined in the `formulas:` section as a fixed-depth chain `class__path__1` … `class__path__8` plus the final `class__path`.
- `class__path__1` = `class` if present, else `type` (so instances enter the hierarchy through their `type`).
- Each `class__path__N` (N>1) = the previous level's linked note's class: `list(formula.class__path__N-1)[0].asFile().properties["class"]` (empty string when the previous level is empty).
- `class__path` = the 8 levels, empties filtered out, each mapped to `asFile().basename`, reversed (root first), joined with `"."`. Example: `Mistral AI` → `Entity.Actor.Company`.
- Views reference formula properties with the `formula.` prefix (e.g. `- formula.class__path` in `order:`); note properties can be referenced bare (e.g. `class`).

## Obsidian Bases formula limits to remember

- Formulas are single expressions stored as YAML strings — no loops or recursion, so hierarchy depth must be hardcoded (currently 8 levels; extend by adding `class__path__9`… and listing it in `class__path`).
- Cross-note lookups (`link.asFile().properties.x`) can be slow in large vaults and do NOT auto-refresh when only the linked note changes — reopen the base to refresh.
- Text literals inside formula strings need their own quotes (nested quoting in the YAML field).
