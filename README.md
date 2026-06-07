# Fabric_Engine
**Tier:** 3 — Infrastructure Layer  
**Status:** FINISHED  
**Studio:** Consuming Fire Studio | KillaB540703  

## Core Function
Maintains the relational fabric between systems, capsules, and workflows.

## CLI Hook
```
run --fabric --sync
```

## Dependencies
Atlas_Mapper

## Architecture Rules
- SOVEREIGN: This system owns only its own output folder.
- MERGE_ALLOWED: false — outputs are never blended with other systems.
- DRIFT_GUARD: true — harness validates input/output schema on every run.
- READ_OTHERS_OUTPUT: true — this system may read other systems' output files as input.
- WRITE_OTHERS_OUTPUT: false — this system NEVER writes to another system's folder.

## Folder Structure
```
/Fabric_Engine/
  capsule_manifest.json   ← system identity and harness rules
  README.md               ← this file
  harness/
    harness.py            ← boundary enforcement wrapper
  output/
    session_*.json        ← all outputs land here, SHA-256 sealed
```

## Output Format
Every output is a SHA-256 sealed JSON file stored in `./output/`.
No output is written to any other system's folder.
