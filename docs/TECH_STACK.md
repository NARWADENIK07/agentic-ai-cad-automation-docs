# Technology Stack

## 1. Design principles

- Prefer a small, understandable stack.
- Keep geometry processing deterministic.
- Use FreeCAD as the source of truth for CAD measurements.
- Add agent orchestration only where multi-step decisions are useful.
- Keep CAD dependencies isolated from the regular API environment.

## 2. Stack selection

| Layer | Choice | Why |
|---|---|---|
| Main language | Python 3 | Strong ecosystem for CAD automation and AI |
| CAD application | FreeCAD | Open-source desktop CAD with Python scripting |
| Geometry kernel | OpenCASCADE via FreeCAD | B-rep geometry and topology operations |
| API | FastAPI | Typed, asynchronous-friendly Python API |
| Schemas | Pydantic | Validate API and tool input/output |
| Agent orchestration | LangGraph | Explicit stateful workflow and approval routing |
| Local model runtime | Ollama | Local inference endpoint |
| Model family | Qwen instruction model compatible with Ollama | Natural-language request interpretation and summaries |
| Frontend | React | Component-based web interface |
| Viewer | Three.js | Browser-side 3D rendering |
| Database | SQLite initially | Low setup overhead for a local prototype |
| Testing | pytest | Unit and integration testing |
| Version control | Git + GitHub | Source control and project portfolio |

## 3. FreeCAD and Python environment

FreeCAD includes compiled Python modules. Their availability depends on the FreeCAD release, Python version, operating system and installation method.

Recommended integration pattern:

1. Keep the FastAPI backend in a normal virtual environment.
2. Configure the FreeCAD executable path.
3. Run a FreeCAD macro/script in the FreeCAD-supported runtime.
4. Exchange job input and output through JSON files.
5. Keep the worker interface independent of FreeCAD-specific objects.

Do not pass live FreeCAD objects between processes. Serialize measurements, identifiers and artifact paths.

## 4. Geometry processing

Use FreeCAD's document API to load files and its Part module to inspect shape data. Typical properties to investigate include:

- `Shape.Solids`
- `Shape.Shells`
- `Shape.Faces`
- `Shape.Edges`
- `Shape.Vertexes`
- `Shape.Volume`
- `Shape.Area`
- `Shape.BoundBox`
- `Shape.isValid()`

Check the installed FreeCAD API documentation for exact availability and behavior. Not every object has a meaningful `Shape`; guard against null or unsupported shapes.

## 5. LLM and agent framework

Ollama serves the selected local model. LangGraph coordinates the workflow and calls typed tools.

The LLM may:
- Interpret a user request.
- Select from available tools.
- Summarize measured results.
- Explain validation findings.
- Draft a proposed operation for review.

The LLM must not:
- Invent measurements.
- Decide that a part is safe without validated engineering evidence.
- Execute arbitrary generated code.
- Bypass approval gates.
- Modify files directly.

## 6. Frontend and 3D viewer

React provides upload, job status and report views. Three.js can render a browser-friendly mesh representation. For the MVP, export a preview representation from the CAD worker rather than attempting to load native FreeCAD documents directly in the browser.

## 7. Database and storage

Start with SQLite for:
- Job records.
- File metadata.
- Analysis status.
- Approval events.
- Modification history.

Store large CAD files and reports on disk, not as large SQLite blobs. Use generated file IDs and store relative paths in the database.

## 8. Initial Python dependencies

Backend environment (versions should be pinned after testing):

```text
fastapi
uvicorn[standard]
pydantic
python-multipart
langgraph
langchain
langchain-ollama
pytest
httpx
```

Install only packages needed by the current milestone. FreeCAD is installed separately and is not assumed to be a pip dependency.

## 9. Hardware considerations

Local model performance depends on the selected model, quantization, available RAM/VRAM and context length. Start with a small instruction model that runs reliably on the development machine. Geometry calculations should not depend on GPU availability.

## 10. Official documentation

- FreeCAD: https://www.freecad.org/
- FreeCAD Python API: https://freecad.github.io/SourceDoc/
- LangGraph: https://docs.langchain.com/oss/python/langgraph/overview
- FastAPI: https://fastapi.tiangolo.com/
- Ollama: https://docs.ollama.com/
- React: https://react.dev/
- Three.js: https://threejs.org/docs/
