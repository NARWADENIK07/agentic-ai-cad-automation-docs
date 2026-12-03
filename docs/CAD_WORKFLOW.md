# CAD Workflow and FreeCAD Integration

## 1. Supported inputs

Initial support:
- `.step` and `.stp`
- `.FCStd`

Planned:
- `.stl` for mesh-specific inspection, implemented separately.

A STEP file often contains boundary-representation geometry but may not preserve the original parametric feature tree. A native FCStd file can preserve FreeCAD document objects and design history, depending on how it was created.

## 2. Worker process contract

The API backend creates a job directory:

```text
data/processed/<job_id>/
├── input/
│   └── source.step
├── request.json
├── result.json
├── logs/
│   ├── stdout.log
│   └── stderr.log
└── output/
```

Example request:

```json
{
  "job_id": "job_0001",
  "operation": "inspect",
  "input_path": "data/processed/job_0001/input/source.step",
  "output_path": "data/processed/job_0001/result.json"
}
```

Paths must be created and resolved by the backend. Do not accept arbitrary paths from the browser or LLM.

## 3. Inspection sequence

1. Check the file exists and is within configured size limits.
2. Determine the supported file format from an allow-list.
3. Open the file in FreeCAD using the appropriate import mechanism.
4. Recompute the document if appropriate.
5. Enumerate document objects.
6. For each object, check whether a usable shape exists.
7. Extract topology counts.
8. Extract volume, area and bounding box when meaningful.
9. Run `isValid()` and capture any exceptions.
10. Serialize finite numeric values and units to JSON.
11. Close the document and exit the worker process.

## 4. Geometry result example

```json
{
  "schema_version": "1.0",
  "job_id": "job_0001",
  "source": {
    "filename": "bracket.step",
    "format": "STEP"
  },
  "objects": [
    {
      "name": "Part_1",
      "type": "Part::Feature",
      "shape_available": true,
      "topology": {
        "solids": 1,
        "shells": 1,
        "faces": 18,
        "edges": 42,
        "vertices": 26
      },
      "measurements": {
        "volume_mm3": 12500.0,
        "surface_area_mm2": 8300.0,
        "bounding_box_mm": {
          "x": 80.0,
          "y": 45.0,
          "z": 12.0
        }
      },
      "validity": {
        "checked": true,
        "is_valid": true
      }
    }
  ],
  "warnings": []
}
```

The values are illustrative. The worker must derive real values from the loaded shape. Unit conversion must be explicit and tested.

## 5. Feature classification

For the initial version, classify surfaces using the surface geometry exposed by FreeCAD. For example, a face may expose a cylindrical or planar surface type. Record classification confidence as deterministic API classification, not AI confidence.

Do not claim that every cylindrical face is a drilled hole. A cylinder may represent a boss, pin, bore, or other geometry. Hole recognition needs additional geometric context and should be treated as a later feature.

## 6. Validation rules

### Initial deterministic rules

- `SHAPE_PRESENT`: a usable shape exists.
- `SHAPE_VALIDITY`: FreeCAD reports the shape as valid.
- `SOLID_COUNT`: compare solid count with an explicit expected count if supplied.
- `BOUNDING_BOX`: compare measured extents with explicit limits if supplied.
- `HOLE_DIAMETER`: compare recognized cylindrical features with explicit specification values only after the feature detector is implemented and tested.

Each rule returns `pass`, `fail`, `warning` or `not_checked`, plus evidence.

## 7. Modification operations

Start with one operation at a time. Fillet and chamfer operations can fail depending on edge selection, radius, topology and model geometry.

Recommended execution procedure:

1. Copy the source file into a new job workspace.
2. Load the copy.
3. Resolve the requested object and sub-elements.
4. Validate operation parameters and units.
5. Apply the operation to the copy.
6. Recompute.
7. Check resulting shape validity and non-null geometry.
8. Export to a new output file.
9. Reopen the exported file in a clean worker and verify it loads.
10. Record the source and output hashes.

Never overwrite the user's original file.

## 8. Error contract

Example:

```json
{
  "status": "failed",
  "error": {
    "code": "CAD_LOAD_FAILED",
    "message": "The CAD file could not be opened.",
    "details": "See the job log for diagnostic information."
  }
}
```

Do not return stack traces or sensitive local paths to the public API response. Keep detailed diagnostics in restricted logs.
