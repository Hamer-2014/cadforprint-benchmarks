# AI CAD prompt comparison, 16 December 2026

## Results

| Initial geometry and one edit | Guided | Plain |
|---|---:|---:|
| Basic | 10/10 | 10/10 |
| Combined | 10/10 | 9/10 |
| Multi-feature | 9/10 | 6/10 |
| All | 29/30 | 25/30 |

The original guided requests and the shorter retest both used 32 calls. The retest used 29,342 input and 22,458 output tokens. Gateway cost increased from USD 1.102952 to USD 1.133056. The gateway reported gpt-6.3-astra. Vendor identity was not independently verified.

Cases 20 and 26 needed a correction after an unavailable slot helper in both runs. Cases 23 and 29 in the plain run stopped at an unsupported starred expression. The 28 remaining STEP solids matched initially. In cases 12, 24 and 26 the requested edits exceeded the generated control limits. Window length reached 48 instead of 50 mm, bolt circle diameter 64 instead of 66 mm, and slot width 9 instead of 10 mm.

Each CSV row pairs the same part across both runs. The JSON records both user prompts and the reference operations. Boxes take width, depth, height, X center, Y center and bottom Z. Cylinders take diameter, height, X center, Y center and bottom Z. Dimensions are in mm. Union operations proceed in sequence unless prefixed by remove. The difference columns are volumes in cubic millimeters. Missing measurements are blank. All results concern digital solids only.

## Protocol fixed before generation

Use all thirty unchanged reference pairs from the previous experiment and the same pinned generator, geometry worker, gateway-reported model and retry policy. Remove the shared coordinate conventions, explicit surface instruction, parameter name, range hints and edit request. Retain every case-specific dimension. One new user request per task, up to two error-directed repairs. No additional paid retries or manual code patches. Score failed jobs as failures.

Primary outcome: in the original XYZ frame, does the initial digital solid match? Same 0.05 mm dimensional and max(0.05 mm³, reference volume × 1e-6) symmetric difference limits. User-facing result is the normalized rendered solid. Orientation discrepancies are reported separately when identified. The second outcome requires the initial match plus one successful single-control edit using the existing sliders. Pick a control based on label, units, default and meaning before scoring; prefer a direct dimension over a derived equivalent. Record name, requested value and effective value. Do not edit code, extend a range, or try another field after observing an edit. Missing, clipped or coupled controls do not count as successful edits if the target is not met.

Count repeated tasks as paired observations, not independent samples from distinct populations. Report per-task changes, failures, usage and runtime. One run per variant and multiple simultaneous wording changes cannot establish a causal effect.
