# CadForPrint geometry benchmarks

Public datasets and reproducible CAD measurements published by [CadForPrint](https://cadforprint.com) (browser-based parametric CAD and free local 3D printing mesh tools).

## AI CAD experiments

The [AI CAD dataset](ai-cad/) includes English prompts, independent reference shapes, and per-part measurements across four study rounds:

- [Three-part parameter edit study](https://cadforprint.com/benchmarks/ai-cad-parameter-edits) (`ai-cad/ai-cad-parameter-edits.csv`)
- [30-part text-to-CAD benchmark](https://cadforprint.com/benchmarks/ai-cad-30-parts) (`ai-cad/ai-cad-30-parts.csv`, `ai-cad/ai-cad-30-parts.json`)
- [Paired prompt specificity comparison](https://cadforprint.com/benchmarks/ai-cad-prompt-comparison) (`ai-cad/round-3/`)
- [Parameter edit retest under stricter rules](https://cadforprint.com/benchmarks/ai-cad-edit-retest) (`ai-cad/round-4/`)

## STL and STEP export comparison

We compared ten default [functional part designs](https://cadforprint.com/templates) on December 16, 2026. [Download the results](results.csv). Each design was built once with its default parameters. We exported both a binary STL mesh and a STEP solid from that same parametric shape.

## What we observed

All ten STEP files reopened as one valid solid each. All ten STL files opened with OpenCascade. Six STEP files were smaller than their STL counterparts. The result depended on the shape.

| Design | STL triangles | STEP faces | STL bytes | STEP bytes |
|---|---:|---:|---:|---:|
| Funnel | 3,276 | 6 | 163,884 | 15,835 |
| Flanged spacer | 1,512 | 6 | 75,684 | 14,680 |
| Divider box | 60 | 21 | 3,084 | 61,422 |

An STL triangle and a STEP face represent different geometric structures. A single curved CAD face can take hundreds of triangles to approximate. File size alone does not measure fidelity.

## Method and limits

The rendering container used build123d 0.9.1 and cadquery-ocp 7.8.1.1.post1. The requested STL linear tolerance was 0.08 mm. For each format and part, we discarded the first read and took the median of the next three in the same local container. The CSV reports these milliseconds in stl_occ_ms and step_occ_ms. We used StlAPI_Reader for the STL shape and build123d.import_step for STEP. The readers perform different work. These times describe this specific run and cannot predict slicer or desktop CAD application load times.

build_ms covers construction and shape validation. export_all_ms includes GLB, STL, STEP and 3MF. Timings exclude network transfers. This is a controlled export comparison. It does not evaluate automated recovery of a CAD solid from an arbitrary STL, AI generation or physical print quality.

## Further checks & free local tools

- [Compare the same enclosure in 3MF and STL](https://cadforprint.com/guides/3mf-vs-stl) using the downloadable file pair.
- [Reproduce seven STL repair cases](https://cadforprint.com/benchmarks/stl-repair) including unresolved boundaries.
- [Free local browser tools](https://cadforprint.com/tools/stl-repair): [STL Repair](https://cadforprint.com/tools/stl-repair), [STL Splitter](https://cadforprint.com/tools/stl-splitter), [3MF Viewer](https://cadforprint.com/tools/3mf-viewer), [Gridfinity Bin Generator](https://cadforprint.com/tools/gridfinity-generator), and [STL to STEP analyzer](https://cadforprint.com/stl-to-step).