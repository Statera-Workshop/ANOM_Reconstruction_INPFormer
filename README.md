# ANOM_Reconstruction_INPFormer

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `monitoring.anomaly_ood` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36: Fashion classes normal, letters anomalous |
| Verdict | **pass** - converged, AUROC above 0.6 |
| Metric | AUROC = **0.9077** (reference: chance / trivial baseline = 0.5) |
| Training loss, first 10 % → last 10 % | 1.76983 → 0.25553 |
| Compute | 0.012 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

INP-Former (Luo et al. 2025) reduced: 8x8 tokens from the frozen ResNet-18 (paper: DINOv2 ViT), 6 learnable queries cross-attend to the image's own tokens to form intrinsic normal prototypes, 2-layer INP-guided decoder (attention keys/values = prototypes only); loss = soft-mined cosine distance (gamma 3) + INP coherence; score = max (1 - cos); normal train 7433, test 6699 (4848 anomalies); steps 3000; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ind_anom.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ind_anom.py --model inp_former
python - <<'EOF'
import json; print(json.load(open("runs/ua_inp_former/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
