# WSL_NoisyLabel_SELF (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | weakly_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **fail** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - not above cross entropy on the noisy labels
- clean test top-1 (36 classes): **0.0479** (reference: 0.771)
- Training loss, first 10 % -> last 10 % of steps: 2.81318 -> 0.10406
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
| Data | Crop36, 40 % label noise |
| Verdict | **fail** - not above cross entropy on the noisy labels |
| Metric | clean test top-1 (36 classes) = **0.0479** (reference: chance / trivial baseline = 0.771) |
| Training loss, first 10 % → last 10 % | 2.81318 → 0.10406 |
| Compute | 0.023 GPU-h on one RTX 4090, seed 777 |

![training loss](results/curve.png)

## Notes

SELF (Nguyen et al. 2020): mean teacher (0.999) with consistency (MSE, weight 1); every 500 steps the training set is filtered to samples whose temporal ensemble (alpha 0.6) of teacher predictions agrees with the noisy label; CE only on the kept samples, consistency on all. Filtering starts after a warm-up of 20 % of the steps on the full noisy set (fix2; without it the half-trained teacher collapsed the kept set to one class); actual label noise 0.391; kept 0.032 of the training crops at the end; 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl_b.py --model self
python - <<'EOF'
import json; print(json.load(open("runs/wslb_self_fix2/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
