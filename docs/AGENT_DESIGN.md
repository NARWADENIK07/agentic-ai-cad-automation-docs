# Agent Design

## 1. Design philosophy

CAD-Agent uses a small set of specialized workflow nodes. They are called agents in the product description, but their actions are constrained by typed tools and deterministic code.

Do not create five independent LLM loops that freely talk to each other. Use one orchestrated graph with explicit state, clear node responsibilities, bounded retries and observable tool calls.

## 2. Agents

### Agent 1: CAD Understanding Agent

**Purpose:** Identify the uploaded model, document objects and available shape information.

Inputs:
- Source file ID
- File format
- User request

Tools:
- `load_cad_model`
- `get_model_metadata`
- `get_object_tree`

Output:
- Object names and types
- Shape availability
- Document metadata
- Load warnings

### Agent 2: Geometry Analysis Agent

**Purpose:** Extract measurable geometric properties.

Tools:
- `get_bounding_box`
- `calculate_volume`
- `calculate_surface_area`
- `count_topology`
- `classify_faces`

Output:
- Units and dimensions
- Topology counts
- Volume and area where meaningful
- Surface classification results
- Measurement warnings

### Agent 3: Design Validation Agent

**Purpose:** Apply configured, deterministic rules to measured geometry.

Initial checks:
- Shape validity.
- Empty/null shape detection.
- Solid count check.
- Required dimension comparison when a specification is supplied.
- Hole diameter comparison when expected values are supplied.

Later checks may include wall thickness, clearance, draft and manufacturability, but only after a defensible geometric algorithm and test fixtures exist.

Output finding schema:

```json
{
  "rule_id": "SHAPE_VALIDITY",
  "status": "pass",
  "severity": "info",
  "message": "The inspected shape reports valid geometry.",
  "evidence": {
    "is_valid": true
  }
}
```

Use `pass`, `fail`, `warning` or `not_checked`. Never mark an unimplemented check as passed.

### Agent 4: CAD Modification Agent

**Purpose:** Prepare and execute allow-listed operations after approval.

Initial operations:
- Change a named editable parameter where the document supports it.
- Create a fillet on explicitly selected edges.
- Create a chamfer on explicitly selected edges.
- Export a new STEP file.

Every operation needs:
- Operation name.
- Source file/version ID.
- Target object.
- Explicit sub-element references if needed.
- Typed parameters with units.
- Preview result.
- Validation result.
- Human approval.

### Agent 5: Engineering Report Agent

**Purpose:** Convert tool results into a readable report.

Report sections:
- Source model and file hash.
- Analysis timestamp and software version.
- Model metadata.
- Measurements and units.
- Validation rules run.
- Findings and evidence.
- Proposed and approved modifications.
- Exported artifact references.
- Limitations and warnings.

The report agent may summarize results but must not alter measured values.

## 3. Shared graph state

Suggested Pydantic or TypedDict state:

```python
class CADAgentState(TypedDict, total=False):
    job_id: str
    source_file_id: str
    source_path: str
    user_request: str
    model_metadata: dict
    geometry_results: dict
    validation_findings: list[dict]
    proposed_operations: list[dict]
    proposal_id: str
    approval_status: str
    execution_results: dict
    report_path: str
    errors: list[dict]
    status: str
```

Keep large binary files out of graph state. Store them on disk and pass file IDs or controlled paths.

## 4. Analysis graph

```mermaid
flowchart TD
    START([Start]) --> LOAD[Load and inspect CAD]
    LOAD --> LOAD_OK{Load successful?}
    LOAD_OK -- No --> ERROR[Record error]
    LOAD_OK -- Yes --> GEO[Extract geometry]
    GEO --> RULES[Run configured checks]
    RULES --> SUMMARY[Summarize evidence]
    SUMMARY --> REPORT[Generate report]
    REPORT --> END([End])
    ERROR --> END
```

## 5. Modification graph

```mermaid
flowchart TD
    START([Start]) --> PARSE[Interpret requested operation]
    PARSE --> ALLOW{Allow-listed operation?}
    ALLOW -- No --> REJECT[Reject or ask clarification]
    ALLOW -- Yes --> VALIDATE[Validate target and parameters]
    VALIDATE --> PREVIEW[Create preview on copy]
    PREVIEW --> PREVIEW_OK{Preview valid?}
    PREVIEW_OK -- No --> REJECT
    PREVIEW_OK -- Yes --> APPROVAL[Pause for human approval]
    APPROVAL --> APPROVED{Approved exact proposal?}
    APPROVED -- No --> CANCEL[Cancel]
    APPROVED -- Yes --> EXECUTE[Execute on new copy]
    EXECUTE --> CHECK[Validate output]
    CHECK --> EXPORT[Export new CAD file]
    EXPORT --> END([End])
    REJECT --> END
    CANCEL --> END
```

## 6. Tool schemas

Use typed schemas and strict validation. Example:

```python
from pydantic import BaseModel, Field

class FilletRequest(BaseModel):
    object_name: str
    edge_names: list[str] = Field(min_length=1)
    radius_mm: float = Field(gt=0, le=20)
```

The maximum radius above is only an example application policy. Choose limits based on the operation and test models; do not treat it as a universal engineering rule.

## 7. Tool safety rules

- Only registered tools are callable.
- Validate every argument on the backend.
- Resolve object and edge identifiers against the loaded document.
- Reject stale or unknown references.
- Enforce units explicitly.
- Use a working copy.
- Require approval for all geometry-changing operations.
- Revalidate the output.
- Record inputs, outputs, failures and approval identity.
- Never expose arbitrary filesystem or shell tools to the LLM.

## 8. Observability

For each graph node, log:
- Job ID
- Node name
- Start/end timestamps
- Tool name and validated arguments
- Tool result summary
- Error category
- Model identifier where an LLM was used

Avoid logging confidential CAD geometry or full file contents unnecessarily.
