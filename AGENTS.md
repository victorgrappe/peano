# AGENTS.md

This vault is also the git monorepo of the Peano project (see README.md for the stack/module/space architecture).

## Module `peano/`

- `peano/md/` — markdown notes with YAML frontmatter properties.
- `peano/base/peano.base` — Obsidian Bases file (core plugin `bases`, enabled in `.obsidian/core-plugins.json`): `filters`, `formulas`, `views`.
- The base only sees notes under `peano/md/` — its filter is `file.path.contains("/md/")`.

## Ontology convention: `class` vs `type`

- Class pages (`Entity`, `Actor`, `Company`, `Software`, `AI Model`, ...) use `class: "[[ParentClass]]"` = subclass-of. `Entity` is the root (no `class`).
- Instance pages (`Mistral AI`, `Mistral Vibe`, ...) use `type: "[[Class]]"` = instance-of (no `class`).
- Property names follow the `prop__subprop` convention (e.g. `wikipedia__cd`, `class__path`).

## Ontology examples

Class page (subclass-of), e.g. `peano/md/Task.md`:

```yaml
---
class: "[[Action]]"
---
```

Instance page (instance-of), e.g. `peano/md/Mistral AI.md`:

```yaml
---
type: "[[Company]]"
wikipedia__cd: Q119718658
---
```

## Current taxonomy

```
Entity
├── Action → Task
├── Actor → Company
└── Software → Application, AI Model
```

## Property vocabulary

| Property | Used on | Meaning |
| --- | --- | --- |
| `class` | class pages | link to parent class (subclass-of) |
| `type` | instance pages | link to class (instance-of) |
| `description` | any note | free text |
| `id` | instances | external identifier (e.g. model API name `mistral-large-4-0`) |
| `created_by` | instances | link to the creating Actor |
| `wikipedia__cd` | any note | Wikidata QID |
| `image` | any note | link to a file in `peano/asset/` |

Links are always `"[[Note Name]]"`. New properties follow `prop__subprop`.

## Class or instance?

- New **kind** of thing → class page, `class:` pointing at the closest existing parent.
- Concrete **thing** → instance page, `type:` pointing at its class.
- Never set both `class` and `type` on the same note. `Entity` is the root and has no `class`.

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
