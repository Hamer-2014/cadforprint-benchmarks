# CadForPrint geometry benchmarks

## AI CAD experiments

The [AI CAD dataset](ai-cad/) includes the measurements, 30 English prompts and original and edited reference shapes. Read the [three-part parameter study](https://cadforprint.com/benchmarks/ai-cad-parameter-edits) and the [30-part benchmark](https://cadforprint.com/benchmarks/ai-cad-30-parts) for the test methods and failures.

| Follow-up | Read the study | Download the data |
|---|---|---|
| Round 3 | [Guided vs. shorter prompts](https://cadforprint.com/benchmarks/ai-cad-prompt-comparison) | [Method](ai-cad/round-3/) · [CSV](ai-cad/round-3/ai-cad-prompt-comparison.csv) · [Prompt pairs and references](ai-cad/round-3/ai-cad-prompt-comparison.json) |
| Round 4 | [Same prompts, revised generation rules](https://cadforprint.com/benchmarks/ai-cad-edit-retest) | [Method](ai-cad/round-4/) · [CSV](ai-cad/round-4/ai-cad-edit-retest.csv) · [Prompts and references](ai-cad/round-4/ai-cad-edit-retest.json) |

Both rounds use the same 30 designs. Match rows by case ID when comparing the results.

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

## Further checks

- [Compare the same enclosure in 3MF and STL](https://cadforprint.com/guides/3mf-vs-stl) using the downloadable file pair.
- [Reproduce seven STL repair cases](https://cadforprint.com/benchmarks/stl-repair) including unresolved boundaries.
