# API Documentation

This document describes the planned FastAPI contract. Endpoints become available as they are implemented; this document is not evidence that the API already exists.

Base path: `/api`

## 1. General conventions

- Content type: `application/json`, except file uploads.
- IDs: server-generated opaque identifiers.
- Units: explicitly named in field names, initially millimetres for length and cubic millimetres for volume when the source units are converted and verified.
- Long-running tasks: return a job ID and expose status/result endpoints.
- Errors: consistent JSON error object.
- File paths: never supplied or controlled directly by the client.

## 2. Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/cad/upload` | Upload a CAD file |
| GET | `/cad/{model_id}` | Retrieve model metadata |
| POST | `/cad/{model_id}/analyze` | Start analysis |
| GET | `/jobs/{job_id}` | Retrieve job status |
| GET | `/cad/{model_id}/geometry` | Retrieve geometry results |
| POST | `/cad/{model_id}/validate` | Run selected validation rules |
| POST | `/cad/{model_id}/modify/preview` | Prepare a modification preview |
| POST | `/cad/{model_id}/modify/approve` | Approve and execute a proposal |
| GET | `/cad/{model_id}/report` | Retrieve report metadata or download URL |

## 3. Upload

`POST /api/cad/upload`

Request: `multipart/form-data`, field `file`.

Allowed extensions initially: `.step`, `.stp`, `.FCStd`.

Example response:

```json
{
  "model_id": "cad_01JEXAMPLE",
  "filename": "bracket.step",
  "format": "STEP",
  "status": "uploaded"
}
```

The server must validate the file extension, content where feasible, size, generated storage name and upload destination.

## 4. Start analysis

`POST /api/cad/{model_id}/analyze`

Request:

```json
{
  "query": "Inspect the model, report dimensions and identify cylindrical faces.",
  "checks": ["SHAPE_VALIDITY", "BOUNDING_BOX"]
}
```

Response:

```json
{
  "job_id": "job_01JEXAMPLE",
  "status": "queued"
}
```

## 5. Job status

`GET /api/jobs/{job_id}`

Example response:

```json
{
  "job_id": "job_01JEXAMPLE",
  "status": "completed",
  "created_at": "2026-12-02T10:00:00Z",
  "completed_at": "2026-12-02T10:00:08Z",
  "result_available": true
}
```

Suggested statuses: `queued`, `running`, `awaiting_approval`, `completed`, `failed`, `cancelled`.

## 6. Geometry result

`GET /api/cad/{model_id}/geometry`

Return the versioned JSON contract described in `CAD_WORKFLOW.md`.

## 7. Modification preview

`POST /api/cad/{model_id}/modify/preview`

Example request:

```json
{
  "operation": "create_fillet",
  "object_name": "Bracket",
  "edge_names": ["Edge3", "Edge4"],
  "radius_mm": 1.5
}
```

Example response:

```json
{
  "proposal_id": "proposal_01JEXAMPLE",
  "status": "preview_ready",
  "source_model_id": "cad_01JEXAMPLE",
  "operation": "create_fillet",
  "parameters": {
    "radius_mm": 1.5
  },
  "preview_valid": true,
  "requires_approval": true
}
```

This is a contract example. The implementation must resolve edge names against the current model and validate that the preview was created successfully.

## 8. Approve modification

`POST /api/cad/{model_id}/modify/approve`

Example request:

```json
{
  "proposal_id": "proposal_01JEXAMPLE",
  "approved": true
}
```

The server must verify:
- The proposal belongs to this model and user/session.
- The source version has not changed.
- The proposal parameters have not changed.
- The preview is still valid.
- Approval is explicit and recorded.

The approval endpoint must not accept a new set of operation parameters. If the proposal changes, create a new proposal and request approval again.

## 9. Error format

```json
{
  "error": {
    "code": "UNSUPPORTED_FILE_FORMAT",
    "message": "This file format is not supported."
  }
}
```

Suggested codes:
- `UNSUPPORTED_FILE_FORMAT`
- `FILE_TOO_LARGE`
- `MODEL_NOT_FOUND`
- `CAD_LOAD_FAILED`
- `WORKER_TIMEOUT`
- `GEOMETRY_EXTRACTION_FAILED`
- `INVALID_MODIFICATION`
- `APPROVAL_REQUIRED`
- `PROPOSAL_STALE`
- `EXPORT_FAILED`

## 10. API documentation UI

FastAPI automatically provides interactive documentation when the app is running, typically at `/docs`. The exact URL depends on the configured host and port.
