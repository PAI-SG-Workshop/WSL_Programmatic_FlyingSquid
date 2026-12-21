# WSL_Programmatic_FlyingSquid

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (label model)` |
| Learning paradigm (method) | weakly_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke (fitted here) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | fitted on the normal training data (no gradient training) |
| Data | Crop36 Fashion crops, ResNet-18 features, 10 synthetic labelling functions |
| Verdict | **pass** - above majority vote |
| Metric | test accuracy (binary) = **0.7337** (reference: chance / trivial baseline = 0.7272) |
| Compute | 0.0 GPU-h on one RTX 4090, seed 777 |


## Notes

FlyingSquid (Fu et al. 2020): closed-form LF accuracies by the triplet method on non-abstaining votes (mean over triplets), naive-Bayes posterior; 7333 unlabelled / 1851 test crops; given LFs: coverage 0.47, accuracies 0.44-0.81; end model on 7313 crops with votes; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl_prog.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl_prog.py --model flyingsquid
python - <<'EOF'
import json; print(json.load(open("runs/wsl_flyingsquid/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
