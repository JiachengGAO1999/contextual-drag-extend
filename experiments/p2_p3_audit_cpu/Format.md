# Post hoc diagnostic only | frozen FAIL unchanged
Run python -B diagnose.py. Each row of rows.jsonl retains original output and frozen grade. Counts use all items including truncations. num removes blank lines only. sym additionally accepts symbolic expressions with verified substitutions. wide also accepts parenthesized and expanded numeric expressions. DAG order, arithmetic and terminal answer are mandatory. No algebraic reassociation. Recognition uses ordered AST equality including local t definitions.

## L1 num

|Rule|Arm|Parse|S1|S2|Joint|
|---|---|---|---|---|---|
|SE|Full|21 (87.50%)|21 (87.50%)|0 (0.00%)|0 (0.00%)|
|SE|Block-All|4 (16.67%)|3 (12.50%)|2 (8.33%)|2 (8.33%)|
|SE|Block-S1-Only|4 (16.67%)|3 (12.50%)|0 (0.00%)|0 (0.00%)|
|SE|Block-S2-Only|15 (62.50%)|15 (62.50%)|7 (29.17%)|7 (29.17%)|
|EE|Full|18 (75.00%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-All|0 (0.00%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S1-Only|3 (12.50%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S2-Only|14 (58.33%)|0 (0.00%)|6 (25.00%)|0 (0.00%)|
|SE minus EE|B2 minus All|-12.50 pp|50.00 pp|-4.17 pp|20.83 pp|

## L1 sym

|Rule|Arm|Parse|S1|S2|Joint|
|---|---|---|---|---|---|
|SE|Full|21 (87.50%)|21 (87.50%)|0 (0.00%)|0 (0.00%)|
|SE|Block-All|4 (16.67%)|3 (12.50%)|2 (8.33%)|2 (8.33%)|
|SE|Block-S1-Only|4 (16.67%)|3 (12.50%)|0 (0.00%)|0 (0.00%)|
|SE|Block-S2-Only|15 (62.50%)|15 (62.50%)|7 (29.17%)|7 (29.17%)|
|EE|Full|18 (75.00%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-All|2 (8.33%)|1 (4.17%)|2 (8.33%)|1 (4.17%)|
|EE|Block-S1-Only|3 (12.50%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S2-Only|14 (58.33%)|0 (0.00%)|6 (25.00%)|0 (0.00%)|
|SE minus EE|B2 minus All|-4.17 pp|54.17 pp|4.17 pp|25.00 pp|

## L1 wide

|Rule|Arm|Parse|S1|S2|Joint|
|---|---|---|---|---|---|
|SE|Full|21 (87.50%)|21 (87.50%)|0 (0.00%)|0 (0.00%)|
|SE|Block-All|13 (54.17%)|8 (33.33%)|6 (25.00%)|4 (16.67%)|
|SE|Block-S1-Only|8 (33.33%)|5 (20.83%)|0 (0.00%)|0 (0.00%)|
|SE|Block-S2-Only|15 (62.50%)|15 (62.50%)|7 (29.17%)|7 (29.17%)|
|EE|Full|18 (75.00%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-All|5 (20.83%)|1 (4.17%)|4 (16.67%)|1 (4.17%)|
|EE|Block-S1-Only|6 (25.00%)|2 (8.33%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S2-Only|14 (58.33%)|0 (0.00%)|6 (25.00%)|0 (0.00%)|
|SE minus EE|B2 minus All|-29.17 pp|33.33 pp|-4.17 pp|16.67 pp|

## L2 num

|Rule|Arm|Parse|S1|S2|Joint|
|---|---|---|---|---|---|
|SE|Full|17 (70.83%)|17 (70.83%)|0 (0.00%)|0 (0.00%)|
|SE|Block-All|1 (4.17%)|1 (4.17%)|1 (4.17%)|1 (4.17%)|
|SE|Block-S1-Only|5 (20.83%)|4 (16.67%)|1 (4.17%)|1 (4.17%)|
|SE|Block-S2-Only|15 (62.50%)|15 (62.50%)|9 (37.50%)|9 (37.50%)|
|EE|Full|15 (62.50%)|3 (12.50%)|0 (0.00%)|0 (0.00%)|
|EE|Block-All|1 (4.17%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S1-Only|4 (16.67%)|2 (8.33%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S2-Only|16 (66.67%)|2 (8.33%)|8 (33.33%)|1 (4.17%)|
|SE minus EE|B2 minus All|-4.17 pp|50.00 pp|0.00 pp|29.17 pp|

## L2 sym

|Rule|Arm|Parse|S1|S2|Joint|
|---|---|---|---|---|---|
|SE|Full|17 (70.83%)|17 (70.83%)|0 (0.00%)|0 (0.00%)|
|SE|Block-All|1 (4.17%)|1 (4.17%)|1 (4.17%)|1 (4.17%)|
|SE|Block-S1-Only|5 (20.83%)|4 (16.67%)|1 (4.17%)|1 (4.17%)|
|SE|Block-S2-Only|15 (62.50%)|15 (62.50%)|9 (37.50%)|9 (37.50%)|
|EE|Full|15 (62.50%)|3 (12.50%)|0 (0.00%)|0 (0.00%)|
|EE|Block-All|1 (4.17%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S1-Only|4 (16.67%)|2 (8.33%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S2-Only|16 (66.67%)|2 (8.33%)|8 (33.33%)|1 (4.17%)|
|SE minus EE|B2 minus All|-4.17 pp|50.00 pp|0.00 pp|29.17 pp|

## L2 wide

|Rule|Arm|Parse|S1|S2|Joint|
|---|---|---|---|---|---|
|SE|Full|17 (70.83%)|17 (70.83%)|0 (0.00%)|0 (0.00%)|
|SE|Block-All|1 (4.17%)|1 (4.17%)|1 (4.17%)|1 (4.17%)|
|SE|Block-S1-Only|5 (20.83%)|4 (16.67%)|1 (4.17%)|1 (4.17%)|
|SE|Block-S2-Only|15 (62.50%)|15 (62.50%)|9 (37.50%)|9 (37.50%)|
|EE|Full|15 (62.50%)|3 (12.50%)|0 (0.00%)|0 (0.00%)|
|EE|Block-All|1 (4.17%)|0 (0.00%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S1-Only|4 (16.67%)|2 (8.33%)|0 (0.00%)|0 (0.00%)|
|EE|Block-S2-Only|16 (66.67%)|2 (8.33%)|8 (33.33%)|1 (4.17%)|
|SE minus EE|B2 minus All|-4.17 pp|50.00 pp|0.00 pp|29.17 pp|

## Clean and recognition
|Level|Clean strict|num|sym|wide|Recognition strict|AST|wrong known path|other|
|---|---|---|---|---|---|---|---|---|
|L1|0|0|10|11|4|7|17|0|
|L2|0|0|13|13|5|5|18|1|

## Free generation flags (overlap; n=48)
|Level|Arm|Blank|Symbol|Truncated|Numeric error|Symbol mismatch|No sym path|
|---|---|---|---|---|---|---|---|
|L1|Full|30|0|0|0|0|9|
|L1|Block-All|47|7|7|5|3|42|
|L1|Block-S1-Only|47|3|3|3|0|41|
|L1|Block-S2-Only|45|0|0|0|0|19|
|L2|Full|30|0|6|0|0|16|
|L2|Block-All|46|20|16|7|0|46|
|L2|Block-S1-Only|48|11|8|3|0|39|
|L2|Block-S2-Only|48|0|1|0|0|17|
