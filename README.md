# SemiSL_Det_RethinkingPL (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (learning algorithm; trained model = perception.detection)` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **fail**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - mAP50 not above the supervised-only reference
- val mAP50 (Car, Pedestrian, Cyclist): **0.2354** (reference: 0.322)
- Training loss, first 10 % -> last 10 % of steps: 2.55809 -> 0.24837
- Our setup is a small, simplified benchmark with a fixed budget and no tuning (see the docstring of the
  script in `code/`), so the cause may be our simplification rather than the method.

## Help wanted: making it converge

Have you trained this model successfully, or can you see what our setup is missing? We would be glad to hear
from you. Please open an **issue** or a **pull request** with:

- the settings (learning rate, schedule, batch size, number of steps) or code changes that made it converge,
- the data you used and the result you obtained,
- any known pitfalls of the method.

Contributions that reach a pass will be credited in this README.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI_5k 160 x 512 (Car / Pedestrian / Cyclist), fixed 10 % of the train frames labelled |
| Verdict | **fail** - mAP50 not above the supervised-only reference |
| Metric | val mAP50 (Car, Pedestrian, Cyclist) = **0.2354** (reference: chance / trivial baseline = 0.322) |
| Training loss, first 10 % → last 10 % | 2.55809 → 0.24837 |
| Compute | 0.065 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Notes

Rethinking Pseudo Labels (Li et al. 2022) reduced: certainty-aware pseudo labels - teacher boxes >= 0.3 weighted by score x localisation certainty (IoU with the best same-class box predicted on the flipped image, flipped back), kept when the weight >= 0.3; per-class re-weighting by inverse pseudo-label frequency; 501 labelled / 4510 unlabelled / 2470 val frames; 6000 steps, evaluated with the EMA teacher; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semidet.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semidet.py --model rethinking_pl
python - <<'EOF'
import json; print(json.load(open("runs/semidet_rethinking_pl/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
