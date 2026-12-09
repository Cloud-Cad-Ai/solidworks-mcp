# Examples

The server name in the client is `solidworks`. Lengths in modeling tools are meters. Angles are radians. Ask in the units you use; the `solidworks` skill tells the client how to convert them.

## Look up an API member

Ask the client to find a SolidWorks API member and show its signature before calling it. The `solidworks-api` skill uses `search_api`, then `describe_api`, and `lookup_api_help` only when the signature has several overloads or an integer flag.

## Change the open model

Ask for one change, then read the tool result before the next change. A write tool uses the installed write policy. That value is `trusted`: the tool runs without a dialog. Set `WritePolicy` to `approve` in [Settings](README.md#settings) when you want a Yes/No dialog. No does not run the tool.

When several steps are already known, the client can send them together with `batch`. If the batch stops early, the next call continues from the failing step.

## Convert 2D drawings and STEP/STL into 3D

CloudCAD AI MCP for SolidWorks can rebuild reference geometry as **native, editable SolidWorks features**—from a 2D drawing (or clear orthographic views) and from an open STEP or STL. It is not limited to leaving an import as a single dumb body.

**Better input → better model.** Put as much engineering truth in the prompt (and in the file you point at) as you can:

- Full path to the drawing, PDF/DXF views, STEP, or STL on this PC
- Units (mm, inch) and material or sheet thickness when it matters
- Which dimensions are critical, which may be approximate, and what must stay parametric
- Design intent: mid-plane symmetry, hole standards, sheet-metal vs solid, assembly vs one part
- What to skip or flag instead of inventing (missing sizes, broken meshes, cosmetic detail)

> Open `D:\Incoming\bracket-revC.pdf`. Build a native SolidWorks part from the orthographic views. Use every dimension shown. Ask before inventing any missing size. Keep mid-plane symmetry. Save under `D:\CAD\Bracket.SLDPRT` and tell me the mass.

> Open `D:\Incoming\housing.step`. Rebuild it as editable SolidWorks features (sketches, extrudes, holes, fillets)—not only an imported solid. Match overall size and the main faces. List anything you had to approximate. Save as `D:\CAD\Housing.SLDPRT`.

> Open `D:\Incoming\scan-bracket.stl`. Rebuild a clean SolidWorks solid that matches the envelope and mounting faces. Ignore mesh noise. Use mm. Tell me which faces stayed approximate.

> From the open drawing views, make a sheet-metal part: 2 mm steel, K-factor 0.44, then show the flat pattern and export DXF.

Vague prompts (“make this 3D”) still run, but sizes, intent, and which faces matter will be guessed. A path plus units plus “ask before inventing” usually wins.

## See the result

After a major feature, the client can call `capture_view` once and quote feature names and mass numbers from that result.

## Shrink the tool list

Cursor sends every enabled tool on each turn. Set `SolidWorksMcp:ToolProfile` to `modeling` in `%USERPROFILE%\CloudCadAi\SolidWorksMcp\appsettings.json` when you want part modeling only. Drawings, sheet metal, assembly, BOM, export, and file admin stay hidden.

```json
{
  "SessionCad": {
    "AttachToRunningSolidWorks": false
  },
  "SolidWorksMcp": {
    "WritePolicy": "approve",
    "ToolProfile": "modeling",
    "MaxToolCalls": 0
  }
}
```

`WritePolicy` accepts `approve`, `read-only`, and `trusted`. The installed value is `trusted`. `MaxToolCalls` of `0` means no ceiling for that host process. Where to find the file and how to edit each value is in [Settings](README.md#settings).
