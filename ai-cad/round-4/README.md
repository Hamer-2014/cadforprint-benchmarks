# Round 4 · Same prompts, revised generation rules

## Results

25 of the 30 tasks passed both settings in round 3 and 29 passed in round 4. Five recovered and one regressed. All 30 initial STEP files matched on the first response. The gateway reported gpt-6.3-astra and 30 requests, 29,734 input tokens and 27,706 output tokens. The measured cost was USD 1.346112. Median request time was 20.281 seconds. No physical parts were tested.

The revised instructions favored usable ranges based on feature limits, disallowed silent clamping and recommended explicit loops and primitive cuts instead of unsupported syntax and slot helpers. The application also validated requested values against ranges and step grids. The sandbox allowlist stayed unchanged.

In case 22 the two independent divider controls both started at 2 mm. Only the X control changed in the scored edit. This left 1,219 cubic millimeters of difference from the target. Changing both in a separate diagnostic reproduced the reference without affecting the score.

CSV rows pair outcomes by case. JSON contains both references and the unchanged prompt for each case. Add primitives in sequence unless prefixed by remove. Box arguments are X length, Y depth, height, X center, Y center and bottom Z. Cylinder arguments are diameter, height, X center, Y center and bottom Z. Units are millimeters. We checked single valid solids with 0.05 mm bounding-box and grounding tolerances. The volume outside the shared intersection, summed for both solids, must not exceed the larger of 0.05 mm³ and one millionth of the target volume.

## Original test plan

Freeze all 30 user prompts, reference solids, intended edits and the geometry scorer from round 3. Use the same gateway-reported model, renderer and retry policy. Change the system prompt and the validation of AI parameter inputs. No hints about test-specific values or part names in the system prompt. Do not retry valid but wrong shapes.

Map each target feature to the matching slider by semantics and defaults before scoring. Submit one intended edit using the strict project validator, without a model call. A rejected change, missing control or clipped value cannot pass. Compare initial and changed STEP solids to the reference using the round 3 dimensions and symmetric-difference limits. Success requires both settings for the same part.

Goal: at least 29 of 30 designs. Keep all failures. Distinguish initial match, recovered response, edited match and rejected edits. These are repeats of known cases, not held-out estimates.
