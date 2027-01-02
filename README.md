# PLACE_Classic_FABMAP

**PAI-SG Phase 11 `FAB-MAP` - S-verification FAILED - challengers welcome**

> Tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| FAB-MAP | `representation.feature_embedding` | non_learning | not_applicable | fail(below_min) | 0.075 | 0 / 1 |

## Method

Bag of 400 visual words, Chow-Liu tree of word co-occurrence, detector model and Bayes rule over places. SIFT words instead of SURF; no new-place model. Reference: grey 32x32 pixels of the single frame; minimum = reference + 0.05 (above 0.90: half of its remaining error must go).

Paper: Cummins & Newman, FAB-MAP: Probabilistic localization and mapping in the space of appearance, IJRR 2008

## Results

Data: KITTI Object images (frame id mod 5 = 0 for testing) joined to a synthetic route; a 96x160 window moves along it. Database traverse with 40 px per frame, query traverse with another speed, darker, blurred, noisy and slightly warped.

Value: recall@1 (a match within 2 database frames is correct).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `cpu_ps_fabmap` | 0.075 | 0.644 | 0.694 | - | fail(below_min) |

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| database | 1196 |
| queries | 1207 |
| simple_reference_recall1 | 0.6444 |
| peak_vram_gb | 0.0 |

</details>

KITTI Object has no second drive through a place, so the route and the change of conditions are synthetic. This says nothing about seasons, day and night or viewpoint changes of real routes. Cause of the failure, checked with the same code on other photographs: without a condition change recall@1 is 0.98, with darker images 0.92, with the noise of this test added 0.37 and with the full dusk condition 0.05. The handcrafted words do not survive this condition change.

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`cpu_ps_fabmap`): fail(below_min) - 0.07512520998716354 < 0.6944

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed, finite output, the repeated run gives the same result, value >= minimum (fixed before the run). Nothing is trained.

## Weights

No weights are released: the algorithm has none.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_seq.py --model fabmap --name cpu_ps_fabmap
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
