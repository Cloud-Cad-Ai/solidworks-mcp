---
name: "solidworks-bridge-tool-selection"
description: "Use before SolidWorks MCP modeling or assembly work for bridge behavior, known limits, and calls that have worked. Named tools and direct API calls are both valid."
---

# SolidWorks bridge: which call to use

The single home for bridge facts learned from real runs (SOLIDWORKS 2026 and 2027 via the SolidWorks MCP). Named feature tools were re-checked live on 2026-12-09 (English SOLIDWORKS 2027, "Input dimension value" on): extrude boss and cut, hole, fillet, chamfer, shell, linear and circular pattern, dimension, relation equal, create_sketch with aliases, set_units, model material, export_dxf, export_pdf, insert/extract BOM in a drawing, check_interference, holes_on_flange, create_section_view. Not yet re-checked on a non-English install: record what happens there. Named tools and `invoke` are both available. The notes below are options, observed behavior, and limits. One failed test does not ban that API everywhere. A confirmed runtime limit is stated as one. The build method is in `solidworks-assembly-build`. When a run finds a new fact, add it here rather than to another skill.

`model` is one way to read or change an existing named dimension, suppression, delete, or material. `invoke` can do those too. `model` delete only reports a leftover equation.

## Written-back values and confirmed limits (do not retry these)
- When a ref or out argument is written, invoke returns it beside the method result: `Result` plus `WrittenBack` in parameter order. In-only arguments are not echoed. A call that does not write a by-ref value keeps today's result. Read `GetEquationParameters2` that way. `OpenDoc6` writes errors and warnings into `WrittenBack`. AddMate5 and RunMacro2 were not re-checked on a live session.
- `IFeature.ModifyDefinition`, `CreateMate(data)`, `EntitiesToMate`, and gear or limit mates through the API are still out.
- Methods that return arrays (`Object[]`) can still come back as handles: transforms, sketch-segment arrays, and the interference manager's component and volume lists through `invoke` (`check_interference` reads the pairs and volumes for you).
- IEquationMgr.Delete and SetEquationAndConfigurationOption return -1 and change nothing, linked or unlinked, in parts and assemblies.
- For any of these: design around it (alternatives below), or use `solidworks-macro-fallback` only if the user agrees to macros. Otherwise record it as an open item.

## Handles and lists
- Late bind runs first. After unknown name (`0x80020006` / `0x80020003`) the server may call one declaring type. The invoke tool has no interface argument. A known handle type is the hint, and only that type is called. If the arguments do not convert, the original unknown-name failure is returned. With no hint, the call runs only when exactly one declaring type matches; two or more are refused. That is how `Select4` on a face or `GetRadius` on a circle segment is reached.
- Absolute paths in `invoke` arguments may use forward slashes; the server turns `C:/a/b.SLDPRT` into `C:\a\b.SLDPRT` (AddComponent5 found nothing with forward slashes).
- `save(path)` fails when the file was not written now (for example a document with that name is already open), with the SaveAs3 error code.
- `IsSame(doc, doc)` with two handles returns same (1).
- `GetPartBox` returns six numbers.
- `MultiSelect2` takes a list of plane handles (objects or live handle id strings); items are passed as `DispatchWrapper`. The wrapper was added because a live list of handles selected nothing.
- `set_property` does not create file custom properties; `set_custom_properties` does.

## Memory (do not skip)
- If memory_* tools are listed (even deferred), load them with ToolSearch at the start and load the `engineering-memory` skill.
- Existing project: call `memory_overview` before the first edit.
- New part/assembly: right after the FIRST save of the top-level file (assembly, or the part if there is no assembly), call `memory_overview` with no project argument. That stores the model.
- At the end of the job, one `memory_note` with the engineer's constraints, decisions, findings and failed attempts.
- Add "Store in memory" as a task in the task list so it can't be forgotten.

## Session safety
- Call `active_document` before the first batch and after any error; "RPC server unavailable" means SolidWorks has crashed or hung: ask the user to restart it, then re-read the model state.
- **A rejected, refused or timed-out call may still have executed.** Re-read the state (feature tree, mate list) before retrying, or you create duplicates.
- Pack allowed steps whose arguments are already known when batching saves round trips. Stop before a step that needs a non-handle return you have not read. `$n` inside an invoke arguments JSON array is substituted. At most 32 steps.
- When a cut, pattern, or hole fails or removes the wrong volume, check the seed body before changing the sketch or the API. Read `mass_properties` (volume and surface area) and `feature_errors`. An unclosed revolve matches volume, reports no feature error, and still breaks every feature after it. A plain hole that patterns on the same axis does not clear that body.
- The batch refuses CloseDoc and NewDocument together, and it refuses more than one OpenDoc or open_or_activate_document with a path (those count together). CloseDoc is the next call after you accept the batch result. NewDocument is its own call. set_units is its own call. save_as is refused inside a batch; save takes a full path as a step.

## Documents
| Task | Option | Notes / limits |
|---|---|---|
| Template path | app GetUserPreferenceStringValue(8) part, (9) assembly | - |
| New doc | app NewDocument(template,0,0,0), then set_units(5) or set_units("MMGS") (own call). swUnitSystem_e: 1 CGS, 2 MKS, 3 IPS, 4 Custom, 5 MMGS | set_units(4): that is Custom, not MMGS; set_units inside a batch |
| Doc handle | Re-read with active_document after any open, activate or close | Reusing old handles; they go stale |
| Open file | `open_or_activate_document` with path, or app OpenDoc(path,1) / (path,2) one at a time | Parallel OpenDoc calls (device timeout). `OpenDoc6` writes errors and warnings into `WrittenBack`. |
| Switch doc | app ActivateDoc(title) | ActivateDoc2 (ref param) |
| Close | app CloseDoc(title) | CloseAllDocuments (refused) |
| Save | save(path) | save_as inside a batch (refused) |
| Export | save(path) with .STEP or .jpg writes a copy; doc stays native | - |

## Sketching
- Plane: create_sketch takes the plane's own name in any language, or the English aliases Front / Top / Right (also XY / XZ / YZ), which map to the 1st / 2nd / 3rd reference plane in the tree. An unknown name returns an error that lists the real plane names. It fails if a sketch is already open. The old "create_sketch(Right) landed on Front" was a non-English install, where "Right Plane" does not exist.
- Through `invoke`, SelectByID2 needs the localized plane name (read it from `list feature_tree`), then SketchManager InsertSketch(true). InsertSketch is a toggle: check the document's ActiveSketch first.
- Faces: Extension SelectByRay picks a face reliably. SelectByID2 with a point picks along the view ray and can get the face behind.
- **Axis mapping:** on the Right Plane, sketch x = −model Z (sketch y = model Y). On a plane parallel to Top, sketch y = −model Z (sketch x = model X). Front: sketch x, y = model X, Y. Confirm on a scratch part for any other plane.
- Exit or delete a sketch: SketchManager InsertSketch(true); select "SketchN" type SKETCH then doc EditDelete.
- Circles: add_sketch_entity(circle) returns a handle that dimension accepts.
- Rectangles: add_sketch_entity(rectangle) (corner, no construction lines). Its returned handle may not dimension; get edge handles with SelectByID2("","SKETCHSEGMENT",x,y,0,...) then SelectionManager GetSelectedObject6(1,-1).
- CreateCenterRectangle: on SOLIDWORKS 2026–2027, diagonal construction lines can get picked by coordinate selection, so a dimension may land on a diagonal. Check a picked segment with get_property ConstructionGeometry and invoke GetLength. `add_sketch_entity(rectangle)` avoids that; use CreateCenterRectangle when it fits the sketch.
- Symmetric lug or eye: SketchManager CreateSketchSlot(0,0,width,x1,y1,0,x2,y2,0,0,0,0,1,true). Auto dims: D1 = width, D2 = centre-to-centre length. Start point stays at the origin.
- **Units:** named tools are meters. `holes_on_flange` diameter is meters; `0.1` or more is refused as millimeters. `set_units`: 1 CGS, 2 MKS, 3 IPS, 4 Custom, 5 MMGS. The `dimension` tool takes meters (radians for angles), reads the value back, and turns off "Input dimension value" (user setting 10) around its own AddDimension2. `relation` kind `equal` is `sgSAMELENGTH`. Sketch coordinates and feature depths through `invoke` and `extrude` are meters.
- AddDimension2 / AddVerticalDimension2 through `invoke`: with "Input dimension value" on (the SolidWorks default) each call opens a modal Modify box that blocks the bridge and crashed SolidWorks in the 2026-12-07 benchmark (the `$n` dimension crash). Before them, read app GetUserPreferenceToggle(10), SetUserPreferenceToggle(10,false), and put the old value back after. Even then prefer sketches that need no position dims: draw at exact coordinates generated from the design state, centre on the origin, place parts by mates.

**Curves and splines**
- Curve through points: `InsertCurveFileBegin()`, `InsertCurveFilePoint(x, y, z)` per point (meters), `InsertCurveFileEnd()`. Creates `CurveN`, type `CurveInFile`.
- Point lists for `CreateSpline2` are a flat array of meters, and a nested array of points is accepted because the codec flattens it. `SimulateNaturalEnds` true was the flag that created the spline in the live check.
- Equation spline: `SketchManager.CreateEquationSpline2(x, y, z, start, end, false, 0, 0, 0, false, false)`. Numbers inside the equation text are document units (mm in MMGS), not meters. The range accepts `pi`.
- 3D sketch: open and close with `doc.Insert3DSketch2(true)`, then confirm `SketchManager.ActiveSketch.Is3D` is true. `Insert3DSketch2(true)` remains the 3D-sketch call. `Insert3DSketch(true)` can leave a planar sketch and drop Z.
- Check a curve with `GetLength` (one number). `GetEquationParameters2` is read from `WrittenBack` beside the invoke result.

## Features
- Named feature tools (`extrude`, `hole`, `edge_feature`, `shell`, `pattern`, `holes_on_flange`) attempt cleanup only when both volumes are readable, a solid exists, and the delta is wrong or zero. Read the cleanup status; a failed call may leave a feature. Unconfirmed volume leaves the feature. A first boss can start with no volume. Mid-plane, through-all, and offset extrude cuts stay `invoke`.
- Blind boss: extrude tool (depth in meters, from sketch plane along normal).
- Cut: extrude tool with cut, or `FeatureCut4` through `invoke` when you need mid-plane, through-all, or offset start. A negative extrude depth cuts the other way (reverse). Signed depth and reverse direction depend on sketch orientation and where the solid sits; check the volume change. A cut sketched on the plane a boss grew from often needs a **negative** extrude depth (positive cuts away from the boss and fails); a cut sketched on a face of the part often goes in with a positive depth.
- `hole`, `shell` open faces, pattern references: get the face or edge handle with Extension SelectByRay, then SelectionManager GetSelectedObject6(1,-1).
- `pattern`: repeat a feature (boss, hole, or cut), not a body. `featureHandle` takes priority. Otherwise, `target: "current selection"` requires one selected feature (mark 4 or unmarked); omit both to use the last solid feature.
- Linear patterns use `directionHandle` and spacing in meters; circular patterns use `axisHandle` and spacing in radians. A single reference selected with mark 1 can replace the handle. Negative spacing reverses direction. After a zero-volume-change failure, retry once with the opposite sign only if the tool confirms removal and the reversed direction matches the intended layout. If cleanup is uncertain, inspect the feature tree first. The named `pattern` tool covers common linear and circular cases; use direct FeatureManager pattern APIs when instance count, spacing, or seed selection need control the named tool does not expose. A circular pattern that works for two instances and returns no feature at the full count on English SOLIDWORKS 2027 often means an unclosed seed solid: confirm surface area before changing pattern method.
- `holes_on_flange`: Up To Next first. Through All is automatic only on a verified single rectangular plate. Success returns the count; `_meta["cwm/endCondition"]` reports the method. Do not force a through cut after a refusal. If cleanup is uncertain or a feature remains, inspect before retrying.
- Mid-plane boss: FeatureManager FeatureExtrusion2(true,false,false,6,0,depth,0.01,false,false,false,false,0,0,false,false,false,false,true,true,true,0,0,false).
- Through-all cut both sides: FeatureManager FeatureCut4(false,false,false,1,1,0.01,0.01,false,false,false,false,0,0,false,false,false,false,false,true,true,true,true,false,0,0,false,false).
- **Cut direction:** with FeatureCut4, Dir = false cuts opposite to the sketch-plane normal; Dir = true along it. A keyway cut the wrong way removes the wrong side or misses: check the volume change.
- Offset-start cut (e.g. a keyway that starts part-way along a shaft): FeatureCut4 with start condition T0 = 3 (offset) and the StartOffset value; describe_api it once before use.
- Revolve: one closed half-profile on a plane through the axis, centreline on the axis; expected volume = Σ π/4·(D²−d²)·L. **Full turn (known-good on English 2027):** mid-plane, Dir1Type 6 (`swEndCondMidPlane`), angle 2π: FeatureManager FeatureRevolve2(true,true,false,false,false,false,6,0,6.283185307179586,0,false,false,0,0,0,0,0,true,true,true). On that stepped-shaft profile, blind Dir1Type 0 with angle 2π still matched volume but surface area was high by about twice the half-profile area (0.01974 m² vs 0.01571 m²) with no feature error; mid-plane gave volume 9.4067e-5 m³ and surface area 0.015708 m². Other revolve angles and end conditions are valid when the intent is not a full symmetric turn; inspect volume and surface area after rebuild.
- Offset plane: select base plane, FeatureManager InsertRefPlane(8,dist,0,0,0,0). Dim name D1@PlaneN.
- Read a value: doc Parameter("D1@Sketch1") then get_property SystemValue (meters).
- Delete a feature: doc FeatureByName("Name") → Feature.Select2(false,0) → doc EditDelete.
- Feature and sketch names keep counting after a delete (Sketch2 deleted, next is Sketch3). List the feature tree before writing equations or deleting by name.
- Materials: see `set-material`; unknown names fail silently through `invoke`, and `model` reports Unknown when the material did not change.

## Equations / global variables
- doc GetEquationMgr; set_property FilePath; set_property LinkToFile true; invoke UpdateValuesFromExternalEquationFile; then Add2(-1, "\"D1@Sketch1\" = \"Bore\"", true). Values in the file are mm.
- Dimension equations added in a part are NOT written back to the shared file.
- Equations cannot be deleted (see above), and deleting a feature or mate leaves its equation behind, broken (Status -1). Never put an equation on something you may delete. Get the dimension right first; if wrong, close without saving and rebuild the document.

## Assembly
- Parts (or sub-assemblies) must be loaded before IAssemblyDoc AddComponent5(path,0,"",false,"",x,y,z). It places the component by its **bounding-box centre**, not its origin, so position by mates.
- The first inserted component is auto-fixed off-origin. Before mating it: SelectByID2("Comp-1@AsmName","COMPONENT",...) then assembly UnfixComponent. Missing this caused an unsolvable coincident mate (55 mm off) and false interference.
- Mates: legacy assembly AddMate(type, align, flip, dist, angle) after selecting two entities with mark 1. Types: 0 coincident, 1 concentric, 5 distance, 6 angle. Align: 0 aligned, 1 anti-aligned, 2 closest.
  - Plane-to-plane distance: align 0 (aligned).
  - Axis-to-plane distance: align 2 (closest); aligned returns error 47 (ill-defined).
  - For a rotated standard part, choose aligned/anti-aligned per plane pair so the mapped frame stays right-handed.
- Plane selection names: "Front Plane@Comp-1@AsmName" type PLANE; assembly planes just "Front Plane"; inside a sub-assembly "Front Plane@Part-1@SubAsm-1@AsmName".
- A distance mate can solve to the wrong side with no error. Fix: doc FeatureByName("DistanceN") then GetSpecificFeature2 then set_property Flipped; if that doesn't clear an error, delete and recreate with the other align option. Confirm with a view or section.
- Mate dim names: D1@DistanceN, so assembly equations can drive positions.
- **Mate status:** mates don't list under the Mates folder through `list`. Walk them from the MateGroup row of `list feature_tree` (the folder name is localized: FeatureByName("Mates") fails on a non-English install) → GetFirstSubFeature → loop GetNextSubFeature, reading Name and GetErrorCode (0 = ok). Decode with get_enum swFeatureError_e (46 over-defined, 47 ill-defined). Check after every new mate. Mates inside a sub-assembly are checked in the sub-assembly document.
- Delete a mate: FeatureByName("CoincidentN") → Select2(false,0) → EditDelete.
- Suppress / unsuppress a component: select it, then EditSuppress2 / EditUnsuppress2. EditUnsuppress2 can return false without unsuppressing: read the component's suppression state back before saving. Hide/show the same way, and restore before saving.
- Gear and limit mates that need a COM object argument are still not possible directly. AddMate5's ref error status comes back in `WrittenBack`; that call was not re-checked on a live session. See `solidworks-assembly-build` 5.2 and 5.3.

## Checks
- Interference: check_interference returns each pair (ComponentName, OtherComponentName) and its volume, excluding hidden bodies and line-to-line contact. An error is not a clear assembly. Through `invoke`, doc InterferenceDetectionManager with TreatCoincidenceAsInterference = false; results are cached, so call Done() and get a fresh manager before recounting, and its pair list comes back as a handle.
- Sections: `create_section_view` through the shaft axes or gear mid-plane, then `capture_view` (or save a .jpg) to inspect inside a housing.
- `mass_properties` against a hand calculation: volume and surface area for a revolve (volume alone can miss an unclosed full turn), centre of gravity for position, mass ÷ volume for a missing material.
- capture_view front/top/isometric after each major step; it resets zoom. Keep images few and small.