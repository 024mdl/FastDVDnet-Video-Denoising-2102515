# Experimental Results
This folder contains the evaluation results produced by the pretrained FastDVDnet model for the video denoising experiments.

## 1. Experimental Overview
- **Model:** FastDVDnet (pretrained weights; no additional training)
- **Dataset:** Set8 (8 video sequences)
- **Noise type:** Additive Gaussian noise
- **Noise levels:** σ = 10, 30, 50, and 60
- **Random seed:** 42
- **Evaluation:** Up to the first 85 frames per sequence, or all available frames if fewer than 85.

## 2. Results Structure
The results are organized as follows:

```text
results/
├── README.md
├── metrics_per_sequence.csv
├── metrics_summary.csv
├── runtime_summary.csv
├── plots/
│   ├── [metric comparison plots]
│   └── ...
├── logs/
│   └── [experiment log files]
└── videos/
    └── [selected visual comparison videos]
```

## 3. Result Files
| File or folder | Description |
|---|---|
| `metrics_per_sequence.csv` | Quantitative evaluation metrics for individual video sequences. |
| `metrics_summary.csv` | Average evaluation metrics across the evaluated sequences. |
| `runtime_summary.csv` | Runtime measurements from the experiments. |
| `plots/` | Graphs visualizing the experimental results. |
| `logs/` | Experiment logs for the evaluated sequences and noise levels. |
| `videos/` | Selected video outputs for visual comparison, if included. |

## 4. Evaluation Metrics
The experiments use the following metrics:

- **PSNR-Y:** Measures reconstruction quality using the luminance component.
- **SSIM-Y:** Measures structural similarity using the luminance component.
- **LPIPS:** Measures perceptual similarity between images.
- **Temporal Warping Error:** Evaluates temporal consistency between consecutive video frames.

## 5. Reproduction
The experiments can be reproduced using the notebook in the `notebooks/` directory and the configuration file in `configs/experiment_config.yaml`.

Refer to the main repository `README.md` for environment setup, dataset preparation, and execution instructions.

The dataset is not included in this repository. Users must obtain the required video sequences separately and arrange them according to the instructions in the main README.
