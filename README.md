# CAD-Agent: Agentic AI-Powered CAD Model Analysis & Automation

CAD-Agent is an intermediate-level, open-source prototype that combines **FreeCAD**, **Python**, **FastAPI**, **LangGraph**, and a locally hosted **Ollama** language model to inspect mechanical CAD models, explain their geometry, run deterministic design checks, and execute approved CAD modifications.

> **Project status:** Documentation and architecture baseline. The first implementation milestone is the FreeCAD inspection engine. Features described as planned are not yet implemented merely because they appear in this documentation.

## 1. What it does

An engineer uploads a supported CAD model and asks a question such as:

> Inspect this bracket, report its overall dimensions, identify cylindrical faces, and check whether the solid is geometrically valid.

The intended workflow is:

1. Upload and validate a CAD file.
2. Run FreeCAD in a separate, controlled process.
3. Extract measurable geometry and model metadata.
4. Run deterministic validation rules.
5. Let LangGraph coordinate specialized agent steps.
6. Present findings with measurements and evidence.
7. Prepare a proposed modification, preview it, and request human approval.
8. Execute only approved operations and export a new file without overwriting the source.
9. Generate a report and retain an audit trail.

The LLM interprets requests and coordinates tools. **FreeCAD and deterministic Python functions perform geometry operations and calculations.** The LLM must not invent measurements or execute arbitrary generated Python.

## 2. MVP scope

### In scope

- STEP (`.step`, `.stp`) and native FreeCAD (`.FCStd`) input.
- FreeCAD-based model loading and inspection.
- Solid, face, edge, vertex, volume, surface-area and bounding-box metadata where available.
- Initial face classification, including planar and cylindrical surfaces where exposed by the geometry API.
- Basic shape validity checks.
- JSON analysis output.
- FastAPI endpoints for upload and analysis.
- LangGraph orchestration for a controlled analysis workflow.
- Ollama-backed natural-language interface.
- Human approval before model-changing operations.
- Export to a new STEP file and an analysis report.

### Not in the first release

- Automatic certification of engineering safety or regulatory compliance.
- Guaranteed manufacturability analysis.
- Reliable wall-thickness analysis for arbitrary models.
- Full feature-tree reconstruction from every STEP file.
- Direct integration with Teamcenter, Siemens NX, or proprietary PLM systems.
- Unrestricted LLM-generated CAD scripts.
- Multi-user enterprise access control.

A geometrically valid solid is not necessarily safe, manufacturable, or compliant with a drawing. Reports must distinguish measured facts, rule-based findings, and AI-generated suggestions.

## 3. Architecture at a glance

```text
Engineer
   |
React UI (later milestone)
   |
FastAPI
   |
LangGraph workflow
   |-- CAD Understanding step
   |-- Geometry Analysis step
   |-- Design Validation step
   |-- Human approval checkpoint (for changes)
   |-- Modification step (approved operations only)
   |-- Report step
   |
Typed tool registry
   |
FreeCAD runner process
   |
FreeCAD Python API / Part module / OpenCASCADE
   |
JSON results + exported CAD artifacts
   |
SQLite metadata, files, reports and audit history
```

See [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md) for details.

## 4. Technology stack

| Area | Technology | Role |
|---|---|---|
| Language | Python 3 | Backend, orchestration and CAD scripts |
| CAD | FreeCAD | Model loading, inspection and modification |
| Geometry | OpenCASCADE through FreeCAD | B-rep geometry operations |
| API | FastAPI + Pydantic | HTTP endpoints and request validation |
| Agents | LangGraph | Explicit, stateful workflow orchestration |
| LLM | Ollama + a compatible Qwen model | Natural-language interpretation and summaries |
| Frontend | React | Upload and analysis interface (later milestone) |
| 3D viewer | Three.js | Browser visualization (later milestone) |
| Initial database | SQLite | Metadata, jobs and audit records |
| Tests | pytest | Unit and integration tests |

Use the Python environment supported by the installed FreeCAD distribution for scripts that import `FreeCAD` or `Part`. Do not assume those compiled modules are available in a normal virtual environment.

## 5. Repository layout

```text
agentic-ai-cad-automation/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── requirements.txt
├── docs/
│   ├── PROJECT_OVERVIEW.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── TECH_STACK.md
│   ├── AGENT_DESIGN.md
│   ├── CAD_WORKFLOW.md
│   ├── API_DOCUMENTATION.md
│   └── IMPLEMENTATION_ROADMAP.md
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── api/routes/
│   │   ├── api/schemas/
│   │   ├── agents/
│   │   ├── cad_engine/
│   │   ├── tools/
│   │   ├── validation/
│   │   ├── services/
│   │   └── database/
│   └── tests/
├── freecad/
│   ├── macros/
│   ├── scripts/
│   └── sample_models/
├── frontend/
├── data/
│   ├── uploads/
│   ├── processed/
│   └── reports/
└── examples/
```

The directories above are the target structure. Create them as implementation work reaches each milestone; empty directories are not functionality.

## 6. Quick start: documentation-first setup

### Prerequisites

- Git
- Python 3 supported by the chosen FreeCAD release
- FreeCAD installed and launchable
- Ollama (needed when LLM integration begins)
- Node.js (needed when React frontend begins)

### Create the repository

```bash
mkdir agentic-ai-cad-automation
cd agentic-ai-cad-automation
git init

mkdir -p docs backend/app backend/tests freecad/scripts freecad/macros \
  freecad/sample_models frontend data/uploads data/processed data/reports examples
```

Copy the documentation files into `docs/` and this README into the repository root.

### Create a backend virtual environment

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the initial API and testing dependencies:

```bash
python -m pip install --upgrade pip
pip install fastapi uvicorn pydantic python-multipart pytest
```

Save a reproducible dependency list after confirming versions work in your environment:

```bash
pip freeze > requirements.txt
```

Do not install or import FreeCAD Python modules blindly using pip. Configure the FreeCAD executable and its Python runtime separately.

### Verify FreeCAD

1. Launch FreeCAD normally.
2. Open the Python console from the View menu.
3. Run:

```python
import FreeCAD
import Part
print(FreeCAD.Version())
```

4. If this succeeds in FreeCAD's console, create a small `.FCMacro` or script and test it there.
5. Record the executable path and supported invocation method in your local `.env` file. Do not commit machine-specific paths or secrets.

### First milestone

The first working deliverable is a script that opens one STEP file in FreeCAD and writes JSON containing:

- Input filename and detected format.
- Object names and types.
- Number of solids, shells, faces, edges and vertices for each inspectable shape.
- Volume and surface area where meaningful.
- Bounding-box X, Y and Z dimensions.
- Shape validity result and any captured error messages.

Do this before connecting an LLM or building a React UI.

## 7. Development principles

1. **Deterministic geometry first:** measurements come from FreeCAD, not an LLM.
2. **Typed tools:** agents can call only registered functions with validated arguments.
3. **Human approval:** any geometry-changing action requires explicit approval.
4. **No destructive writes:** source files are immutable; export a new version.
5. **Traceability:** preserve tool inputs, outputs, timestamps, approvals and errors.
6. **Fail safely:** unsupported or ambiguous requests should be rejected or clarified.
7. **Test with known models:** keep small sample models and expected measurements in the test suite.

## 8. Documentation index

- [Project overview](docs/PROJECT_OVERVIEW.md)
- [System architecture](docs/SYSTEM_ARCHITECTURE.md)
- [Technology stack](docs/TECH_STACK.md)
- [Agent design](docs/AGENT_DESIGN.md)
- [CAD workflow](docs/CAD_WORKFLOW.md)
- [API documentation](docs/API_DOCUMENTATION.md)
- [Implementation roadmap](docs/IMPLEMENTATION_ROADMAP.md)

## 9. Official references

- FreeCAD: https://www.freecad.org/
- FreeCAD Python scripting tutorial: https://wiki.freecad.org/Python_scripting_tutorial
- FreeCAD Part scripting: https://wiki.freecad.org/Part_scripting
- FreeCAD Python API: https://freecad.github.io/SourceDoc/
- LangGraph: https://docs.langchain.com/oss/python/langgraph/overview
- FastAPI: https://fastapi.tiangolo.com/
- Ollama: https://docs.ollama.com/
- Three.js: https://threejs.org/docs/

## 10. License and CAD sample data

Choose a repository license before publishing. FreeCAD is LGPL-licensed; your application may use a different license, but review dependencies and redistribution obligations. Use CAD sample files that you created or that have a license permitting redistribution. Do not upload employer, customer, or confidential engineering data.
