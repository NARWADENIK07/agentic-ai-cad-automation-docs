# System Architecture

## 1. Architectural style

CAD-Agent uses a layered architecture with an explicit LangGraph workflow and a separate FreeCAD worker process.

The API and agent orchestration should not import FreeCAD modules directly. Instead, the backend sends a structured job to a FreeCAD runner and receives JSON results and artifact paths. This isolates compiled CAD dependencies and makes failures easier to contain.

## 2. High-level diagram

```mermaid
flowchart TD
    USER[Engineer] --> UI[React UI - later milestone]
    UI --> API[FastAPI]
    API --> JOB[Analysis Job Service]
    JOB --> GRAPH[LangGraph Orchestrator]

    GRAPH --> UNDERSTAND[CAD Understanding Node]
    GRAPH --> GEOMETRY[Geometry Analysis Node]
    GRAPH --> VALIDATE[Design Validation Node]
    GRAPH --> APPROVAL[Human Approval Gate]
    GRAPH --> MODIFY[CAD Modification Node]
    GRAPH --> REPORT[Report Node]

    UNDERSTAND --> TOOLS[Typed CAD Tool Registry]
    GEOMETRY --> TOOLS
    VALIDATE --> TOOLS
    MODIFY --> TOOLS

    TOOLS --> RUNNER[FreeCAD Runner Adapter]
    RUNNER --> WORKER[Isolated FreeCAD Process]
    WORKER --> OCC[FreeCAD API / Part / OpenCASCADE]

    GRAPH --> LLM[Ollama LLM]
    API --> DB[(SQLite Metadata)]
    WORKER --> ARTIFACTS[(CAD Files / JSON / Reports)]
    REPORT --> ARTIFACTS
```

## 3. Components and responsibilities

### 3.1 React frontend

Planned responsibilities:

- Upload supported CAD files.
- Display upload and analysis job status.
- Render a browser-compatible model preview.
- Show measurements, checks, findings and evidence.
- Display proposed modifications.
- Capture explicit human approval.
- Provide download links for generated artifacts.

The frontend is not required for the first two milestones. Use FastAPI's interactive API docs or curl while building the backend.

### 3.2 FastAPI backend

Responsibilities:

- Validate requests and upload constraints.
- Create analysis jobs and assign IDs.
- Store metadata and job status.
- Call the LangGraph workflow.
- Return structured results and artifact references.
- Enforce authorization and approval checks when authentication is added.

### 3.3 LangGraph orchestrator

The graph coordinates deterministic tools and LLM interpretation. The graph state should contain:

- `job_id`
- `source_file_id`
- `user_request`
- `model_metadata`
- `geometry_results`
- `validation_findings`
- `proposed_operations`
- `approval_status`
- `execution_results`
- `report_path`
- `errors`
- `status`

The graph should use conditional edges to skip irrelevant steps and route failed operations to an error-handling node.

### 3.4 FreeCAD runner

Responsibilities:

- Resolve the configured FreeCAD executable/runtime.
- Create a per-job working directory.
- Pass a JSON job specification to a script or macro.
- Execute the FreeCAD process with a timeout.
- Capture standard output and error.
- Read and validate the result JSON.
- Return generated artifacts to the backend.

Do not concatenate user input into shell commands. Use subprocess argument arrays, controlled paths and timeouts.

### 3.5 FreeCAD worker

The worker performs actual CAD operations:

- Open STEP or FCStd input.
- Enumerate document objects.
- Access `Part.TopoShape` data.
- Calculate supported measurements.
- Run shape validity checks.
- Apply allow-listed operations to a copy.
- Export new artifacts.

### 3.6 Storage

Initial storage:

- SQLite: job metadata, file metadata, approvals and audit events.
- Local filesystem: uploaded files, temporary workspaces, exports and reports.

Later, the system can move to PostgreSQL and object storage if deployment needs justify it.

## 4. Data flow: analysis

1. Client submits a file and natural-language request.
2. API checks extension, file size and request fields.
3. API stores the source file using a generated identifier.
4. API creates an analysis job.
5. LangGraph calls the CAD metadata tool.
6. Tool adapter starts the FreeCAD worker.
7. Worker writes a JSON result and optional preview artifact.
8. Geometry and validation nodes process the measured data.
9. Report node creates a report.
10. API returns job status and result references.

## 5. Data flow: modification

1. User requests a supported operation.
2. Agent maps the request to an allow-listed operation schema.
3. Backend validates the target object, selected sub-elements and parameters.
4. Worker creates a separate working copy.
5. Worker generates a preview or trial result.
6. Backend presents the proposal, parameters and preview to the user.
7. User explicitly approves the exact proposal.
8. Backend verifies the approval is still valid for that proposal and source version.
9. Worker executes the operation on a copy.
10. Worker validates the resulting shape and exports a new file.
11. Backend records the before/after metadata and audit event.

Approval must be tied to a specific proposal hash or immutable proposal ID. If parameters change, previous approval is invalid.

## 6. Process and trust boundaries

- Treat uploaded CAD files as untrusted input.
- Run CAD processing in a restricted worker process.
- Set execution time and memory limits where supported.
- Do not expose arbitrary filesystem paths to the LLM.
- Do not let the LLM generate and execute arbitrary Python.
- Restrict tools to a registry with typed schemas.
- Store source files read-only after upload.
- Keep temporary files inside a per-job directory.
- Clean up temporary workspaces according to a retention policy.

## 7. Failure handling

| Failure | Expected handling |
|---|---|
| Unsupported extension | Reject before starting worker |
| Corrupt or unreadable CAD file | Mark job failed with safe error |
| FreeCAD executable missing | Configuration error with setup guidance |
| Worker timeout | Terminate worker and mark timeout |
| JSON output malformed | Mark worker result invalid; retain logs |
| Invalid shape | Report invalidity; do not modify/export as successful |
| Modification fails | Preserve source; discard failed output |
| LLM unavailable | Allow deterministic inspection without natural-language summary |
| Approval missing | Do not execute modification |

## 8. Deployment topology

For local development, run FastAPI and Ollama as separate processes. Run FreeCAD only when a CAD job is submitted. The React frontend can be added after the backend workflow is stable.

A production deployment should isolate CAD workers from public-facing API processes and use a job queue for long-running tasks.
