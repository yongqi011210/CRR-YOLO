# CRR-YOLO: A Task-Specific Collaborative Framework for Rotated SAR Ship Detection

CRR-YOLO is an end-to-end rotated object detection framework built upon YOLOv8-OBB for ship detection in synthetic aperture radar (SAR) imagery. It integrates cascaded angle refinement, pre-fusion directional feature attention, and rotation-aware bounding box regression.

## Key Features

- **Cascade-YOLO:** two-stage angle refinement with Cross-Stage Attention (CSA), progressively refining orientation representations across cascade stages.
- **Rotation-Consistent Feature Attention (RCFA):** multi-directional feature responses are weighted and aggregated before FPN/PAN fusion, with channel gating and residual enhancement. The implementation does not use geometric feature rotation or grid sampling.
- **Rotation-Aware Bounding Box Regression (RABR):** direction-aware feature enhancement with four variants: RABR-S, RABR-C, RABR-M, and RABR-MC. RABR-MC combines multi-scale feature fusion and channel attention.
- **Integrated CRR-YOLO:** combines Cascade-YOLO, RCFA, and RABR-MC in one YOLOv8-OBB detection pipeline.

## Repository Structure

The implementation is retained in the historical `CRU-YOLO/` subdirectory; this folder name is not changed by renaming the GitHub repository.

```text
CRR-YOLO/
├── CRU-YOLO/
│   ├── cascade-yolov8-obb.yaml
│   ├── ssdd.yaml
│   ├── train.py
│   ├── eval.py
│   ├── predict.py
│   └── ultralytics/
│       └── nn/
│           ├── tasks.py
│           └── modules/
│               ├── CascadeHead.py
│               ├── rcfa.py
│               └── __init__.py
├── train.py        # Separate legacy script; not the CRR-YOLO training entry point
├── LICENSE
└── README.md
```

## Environment and Installation

The modified Ultralytics code in this repository is based on **Ultralytics 8.3.203**. The repository is a project source snapshot rather than a complete standalone Ultralytics distribution. For reproduction, prepare a compatible Ultralytics 8.3.203 environment and integrate the supplied modified source files and module registrations. Configure dataset paths locally before training.

The historical repository URL below remains valid through GitHub's automatic redirect after the repository is renamed:

```bash
git clone https://github.com/yongqi011210/CRU-YOLO.git CRR-YOLO
cd CRR-YOLO/CRU-YOLO
```

## Model Configuration

The supplied `cascade-yolov8-obb.yaml` configures the cascade head as follows:

```yaml
- [[18, 21, 24], 1, OBB_CascadeHead, [nc, 1, 2, True, "mc", False, False]]
```

The arguments are `[nc, ne, cascade_stages, use_csa, rabr_mode, return_all_stages, debug]`.

- `nc`: number of object classes.
- `ne`: angle representation dimension.
- `cascade_stages`: number of angle-refinement stages.
- `use_csa`: enable Cross-Stage Attention.
- `rabr_mode`: select `none`, `s`, `c`, `m`, or `mc`.
- `return_all_stages`: optionally return intermediate angle predictions.
- `debug`: enable debugging output.

## Training Example

After preparing the compatible environment and configuring the dataset YAML, a command-line training example is:

```bash
yolo obb train model=cascade-yolov8-obb.yaml data=ssdd.yaml imgsz=512 batch=4 epochs=50 device=0 pretrained=False workers=0
```

This is an example invocation, not a complete reproduction protocol. The checked-in `ssdd.yaml` is a historical configuration with a machine-specific dataset path and `val: test`. For a sound experimental workflow, create a validation split from the designated training partition and reserve the official test partition for final evaluation only.

## Reported Results

The complete CRR-YOLO model reports the following AP50:95 results in the revised manuscript:

| Dataset | Offshore | Inshore |
| --- | ---: | ---: |
| RSDD-SAR | 0.7621 | 0.5353 |
| SSDD+ | 0.7990 | 0.6364 |

RABR-MC achieves the highest AP50:95 among the four RABR variants across the four reported dataset subsets. However, other variants lead on some Recall, Precision, or AP50 results. Likewise, the full model's advantage over individual and paired module combinations depends on the scene subset and evaluation metric; the reported results do not imply uniform superiority on every metric.

## Citation

```bibtex
@article{CRRYOLO2026,
  title   = {CRR-YOLO: A Task-Specific Collaborative Framework for Rotated SAR Ship Detection},
  author  = {Kang, Yongqi and Qu, Haiping},
  journal = {Marine Geodesy, under review},
  year    = {2026}
}
```

## License

The repository includes an Apache License 2.0 license file. Some included Ultralytics-derived source files are subject to their upstream AGPL-3.0 terms. Review the relevant source headers and license terms before reuse or redistribution.

## Acknowledgements

- Ultralytics YOLO
- OpenMMLab
- Public SAR ship detection datasets, including RSDD-SAR and SSDD+
