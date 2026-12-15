# Mechanical design skill set

| Layer | Skill | Role |
|---|---|---|
| Job / process | cad-design-orchestrator | Plans agents, shared files (design_state, trace, status), product structure, quality checks |
| Engineering | mechanical-reasoner | Assumptions, calculations (scripts/mech_calc.py), formula cross-checks, what governs each size |
| Concept | concept-machine-visualizer | Alternatives, weighted selection, concept sheet + concept.json (scripts/render_concept.py) |
| CAD method | solidworks-assembly-build | Frames, equations file, parts, sub-assemblies in dependency order, mate schemes, checks |
| CAD method | solidworks-sheet-metal-build | Native sheet-metal parts: base and edge flanges, corners, K-factor, flat pattern checks |
| CAD method | solidworks-hole-wizard | Hole Wizard clearance, tapped and dowel holes with callout names, metadata and checks |
| CAD calls | solidworks-bridge-tool-selection | Bridge behavior, limits, and calls that have worked |
| CAD fallback | solidworks-macro-fallback | Macro route, only with the user's agreement |
| Procedure | set-material | Assign and verify library materials |

| Core tools | solidworks | Drive the open SolidWorks model (named tools or direct API) |
| Core tools | solidworks-api | Look up and invoke SolidWorks API members |
| Core tools | solidworks-procedure | Turn a successful conversation into a procedure skill |
| Superseded | solidworks-parametric-assembly-build | Merged into solidworks-assembly-build; kept for reference |
| Superseded | solidworks-motion-mates | Merged into solidworks-assembly-build; kept for reference |
| Core tools | engineering-memory | Read the model cache and saved notes before a change. Installed with the other skills. |

Each folder is a standalone skill (SKILL.md plus any scripts/references/assets). A release copies every folder into the public `skills/` directory. `--install-skill` copies this folder.
