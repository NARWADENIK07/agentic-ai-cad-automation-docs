# Implementation Roadmap

## Overview

Target duration: approximately six weeks for an intermediate-level prototype. Actual time depends on familiarity with FreeCAD, the local machine and the complexity of test geometry.

Build and verify the CAD engine before adding agents or a frontend.

## Phase 0 — Repository and environment

Tasks:
- Create the GitHub repository.
- Add documentation, license and `.gitignore`.
- Install FreeCAD and Python.
- Verify `import FreeCAD` and `import Part` inside FreeCAD's Python console.
- Record the FreeCAD executable path locally.

Exit criteria:
- FreeCAD launches.
- A basic macro/script runs.
- Repository is initialized and documentation is committed.

## Week 1 — FreeCAD inspection foundation

Tasks:
- Create a FreeCAD inspection macro or script.
- Load one STEP sample.
- Enumerate document objects.
- Detect objects with usable shapes.
- Extract topology counts.
- Extract bounding box, area and volume.
- Check shape validity.
- Serialize results to JSON.

Exit criteria:
- A known STEP model produces valid JSON.
- Errors are handled without crashing the backend.
- Measurements are checked against FreeCAD's GUI.

## Week 2 — Geometry engine and tests

Tasks:
- Add support for FCStd.
- Add planar/cylindrical surface classification.
- Normalize units and document them.
- Add malformed and multi-solid test models.
- Add pytest tests around serialized results.
- Record FreeCAD version in results.

Exit criteria:
- Inspection works on several test models.
- Unsupported objects and empty shapes are handled.
- Expected values are verified within chosen tolerances.

## Week 3 — FastAPI and worker adapter

Tasks:
- Build upload endpoint.
- Generate model and job IDs.
- Create per-job working directories.
- Implement FreeCAD subprocess adapter.
- Add timeouts and log capture.
- Return job status and JSON results.

Exit criteria:
- User can upload a STEP file and retrieve analysis results through the API.
- API process does not import FreeCAD modules directly.
- Worker failure is isolated and reported.

## Week 4 — LangGraph and Ollama

Tasks:
- Install and configure Ollama.
- Select a local instruction model that fits the machine.
- Define graph state.
- Implement CAD understanding, geometry and validation nodes.
- Register typed tools.
- Ground summaries in tool output.
- Add graceful fallback when the LLM is unavailable.

Exit criteria:
- Natural-language requests trigger the correct deterministic tools.
- Agent cannot call unregistered tools.
- Measurements in responses match worker output.

## Week 5 — Safe modification and approval

Tasks:
- Implement one modification operation, such as fillet, on a test model.
- Validate object and edge references.
- Create preview on a copy.
- Add proposal IDs and approval state.
- Execute only approved, unchanged proposals.
- Validate and export new STEP file.
- Record before/after metadata.

Exit criteria:
- No operation executes without approval.
- Source file is unchanged.
- Exported model reopens and passes the configured validity check.

## Week 6 — UI, reports and demonstration

Tasks:
- Build a basic React upload and result interface.
- Add a browser-compatible model preview if feasible.
- Display measurements and validation evidence.
- Generate HTML or PDF report.
- Add end-to-end tests.
- Record a short demo.
- Update README with screenshots and limitations.

Exit criteria:
- Complete demonstration from upload to report.
- Installation steps work on a clean development setup.
- Known limitations are documented.

## Suggested first sprint checklist

- [ ] Create repository.
- [ ] Add documentation files.
- [ ] Add `.gitignore`.
- [ ] Add `.env.example`.
- [ ] Install FreeCAD.
- [ ] Verify FreeCAD Python console imports.
- [ ] Create `freecad/scripts/inspect_model.py`.
- [ ] Test on one simple STEP model.
- [ ] Save first JSON output.
- [ ] Commit milestone 1.

## Definition of done

A feature is done only when:
- It has an implemented code path.
- Inputs are validated.
- Success and failure paths are tested.
- Output is documented.
- It does not bypass approval or overwrite source data.
- The README does not claim unsupported functionality.
