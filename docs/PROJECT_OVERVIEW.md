# Project Overview

## 1. Project identity

- **Name:** CAD-Agent
- **Repository:** `agentic-ai-cad-automation`
- **Category:** Agentic AI / CAD automation / engineering productivity
- **Level:** Intermediate
- **Primary CAD platform:** FreeCAD
- **Primary language:** Python

## 2. Problem statement

Mechanical CAD inspection often involves repetitive work: opening models, inspecting geometric entities, measuring dimensions, checking shape validity, and documenting findings. These steps can be time-consuming, particularly when the engineer must repeat them across multiple models.

CAD-Agent aims to provide a natural-language interface to a controlled set of CAD inspection and automation tools. It combines deterministic geometry processing with an agent workflow that chooses and sequences those tools.

## 3. Proposed solution

The system accepts a CAD model and a user request. It converts the request into a controlled workflow, calls FreeCAD-backed tools, collects structured measurements, applies configured validation rules, and produces an evidence-based report.

For modification requests, the system prepares a proposal and preview. A human must approve the operation before it runs.

## 4. Goals

- Inspect STEP and FCStd models using FreeCAD.
- Extract geometric metadata reproducibly.
- Detect selected geometric surface types.
- Apply configurable, deterministic checks.
- Explain findings in natural language without changing source measurements.
- Execute a limited set of approved modifications.
- Export new CAD files and retain a change record.

## 5. Non-goals

- Replace a professional CAD package.
- Guarantee design safety or regulatory compliance.
- Automatically infer complete design intent from all neutral-format CAD files.
- Perform high-fidelity FEA or CFD in the MVP.
- Connect to private enterprise systems without authorized access.
- Let an LLM run arbitrary shell commands or Python scripts.

## 6. Target users

- Mechanical engineering students learning CAD automation.
- Engineers who need repeatable first-pass model inspection.
- Developers prototyping AI-assisted engineering workflows.
- Educators demonstrating CAD APIs and agent orchestration.

## 7. Core use cases

### UC-01: Inspect a CAD model

1. User uploads a supported file.
2. Backend validates file type and size.
3. FreeCAD loads the file in an isolated worker process.
4. Geometry extractor returns metadata.
5. Report agent summarizes the measured results.

### UC-02: Ask a geometry question

Example: “How many cylindrical faces are in this model?”

The orchestrator invokes the geometry tool. The answer must be grounded in the tool result. If a cylindrical face count is not available or cannot be reliably classified, the system reports that limitation.

### UC-03: Run a design rule

Example: “Check whether the hole diameters match the supplied specification.”

The validation engine compares measured values with a user-provided or configured rule. It must not invent the specification.

### UC-04: Propose a modification

Example: “Add a 1.5 mm fillet to these selected edges.”

The system validates the target object, edge references and radius, prepares a preview on a copy, and asks for approval. Only an approved operation is executed and exported.

## 8. Success criteria

The MVP is successful when:

- A supported STEP file can be loaded through the FreeCAD runtime.
- Geometry metadata is returned as valid JSON.
- Measurements match FreeCAD inspection for a known test model within an explicitly defined tolerance.
- Invalid input and failed geometry operations produce clear errors.
- Agent answers cite the tool results used to generate them.
- No modification runs without approval.
- Original input files remain unchanged.
- An exported modified model can be reopened in FreeCAD.

## 9. Assumptions and constraints

- FreeCAD is installed on the machine running the CAD worker.
- FreeCAD Python modules are available only through the configured FreeCAD runtime.
- STEP files may not preserve the original parametric feature history.
- Geometry calculations depend on units and model tolerance.
- Initial design checks are limited to implemented rules and supported geometry.
- The local LLM may be slower or less capable depending on hardware and model size.
