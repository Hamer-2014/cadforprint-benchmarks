# AI CAD case studies, 16 December 2026

The first CSV contains three functional parts evaluated at their initial dimensions and after one edit. Its measurement protocol checked dimensions and cross-sections on reopened STEP files. In an additional test, a 52 mm hole spacing command produced 51 mm because the 60 mm plate required two 2 mm margins around 5 mm holes.

The second study used 30 new English prompts. Each specifies an editable parameter name and a second value. These prompts are more constrained than ordinary free text. Each was run once with up to two sandbox-directed retries. No fallback model was enabled. The gateway reported gpt-6.3-astra. The local renderer used build123d and OpenCascade. The same generated code was run again with a single changed input and no further model request.

27 of 30 passed on the first response. Two needed a correction after an unavailable slot helper. Case 29 stopped at a forbidden starred expression. The 29 successful designs passed at both sizes. The failed case stays in the denominator. There were 32 API responses, 30,839 input tokens and 21,406 output tokens. The observed account delta was USD 1.102952. The median summed request time per prompt was 16.2035 seconds, excluding local rendering.

## Reading the references

The JSON contains the fixed user prompts and independent reference shapes. Build in order, joining solids unless the operation starts with remove. Box arguments are X length, Y depth, height, X center, Y center, bottom Z. Cylinder arguments are diameter, height, X center, Y center, bottom Z. All dimensions are millimeters. Coordinates use the same centered XY reference as the rendered outputs.

Both exports had to be single valid STEP solids, grounded within 0.05 mm, with exterior dimensions within 0.05 mm per axis. We also compared solid volumes outside the intersection. The sum of absolute differences from the intersection volume could not exceed the greater of 0.05 cubic millimeters and one millionth of the reference volume. The edited parameter had to equal the specified value. Empty error fields indicate missing geometry. This checks a particular digital solid at two settings, not physical tolerance, mechanical performance, or general AI accuracy.
