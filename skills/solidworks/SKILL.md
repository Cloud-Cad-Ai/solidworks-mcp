---
name: solidworks
description: Drive the open SolidWorks model with named tools. Lengths are meters. Angles are radians. When memory_* tools are listed and this is a new part or assembly, save it, then follow the engineering-memory skill's New project section.
---

The SolidWorks MCP server does the work. This skill has no session state. Read the latest tool result.

When `memory_*` tools are listed and this is a new part or assembly, save it, then follow the engineering-memory skill's New project section.

Prefer a named tool when one matches. LRead `units` on the tool result. Convert that unit to meters before every length and diameter, including `hole` and `holes_on_flange`: mm÷1000, cm÷100, m unchanged, in×0.0254, ft×0.3048. The number on the screen is not the argument. Angles are radians. A diameter is meters too, including `hole` and `holes_on_flange` (5 mm is 0.005).

Pack every allowed step whose arguments you can write now into `batch`. `$0` is the handle from the first step, `$1` from the second, including a quoted `$0` inside an invoke arguments JSON array or object. At most 32 steps. Nested `batch` is refused.

Stop the batch before a step whose tool is not allowed, or whose arguments need a returned value that is not a handle. Allowed: `invoke`, `get_property`, `set_property`, `get_object`, `release_object`, `active_document`, `get_enum`, `open_or_activate_document`, `create_sketch`, `add_sketch_entity`, `extrude`, `edge_feature`, `pattern`, `mass_properties`, `save`, `rebuild`, `hole`, `shell`, `dimension`, `relation`, `extract_part_data`, `feature_errors`, `whats_wrong`.

Do not put `CloseDoc` and `NewDocument` in the same steps array. That pair has crashed SolidWorks. `CloseDoc` is the next call after you accept the batch result, so a wrong result still has the document open. `NewDocument` is its own call. `set_units` is its own call. `save_as` is refused inside a batch; `save` takes a full path as a step. One `OpenDoc` per call.

Read the one batch result. Continue from the failing step. A refusal or `confirmation_required` did not run.

To change an existing dimension, feature, mate, or material, call `model`. `change` writes one SolidWorks name (`D1@Sketch1`, or `D1@Sketch1@Bracket-1@Asm` in an assembly) and returns only the read-back. It does not rebuild. Call `check`, `mass_properties`, or `whats_wrong` when the body needs judging. Use `invoke` only to create geometry that has no id yet. `dimension` creates a sketch dimension; `model` changes one that already has a name.

Before creating dimensions via `invoke` (including batches), verify “Input dimension value” is off on `application`. Save `GetUserPreferenceToggle(10)` once, use `SetUserPreferenceToggle(10,false)` if needed, and restore the original even on failure.

Try to fully define each sketch with dimensions and relations that preserve design intent. Check `sketchDefinition` when available. If further constraints would change the intended geometry or require repeated attempts, verify the geometry and continue modelling if it matches the design. Report any sketches left under-defined.

Call `capture_view` once per answer, after a major feature. Quote feature names and mass numbers from the tool result. Do not recap the JSON.

`assembly_parts` and `assembly_structure` return a capped component list (name, path, resolved, quantity). A large `extract_bom` result may be truncated.
