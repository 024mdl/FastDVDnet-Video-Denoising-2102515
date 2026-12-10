# Experimental Results

This folder contains the experimental results obtained from evaluating the pretrained FastDVDnet model on the Set8 video dataset.

## 1. Experiment Configuration
- **Dataset:** Set8 (8 video sequences)
- **Model:** Pretrained FastDVDnet
- **Noise type:** Additive Gaussian noise
- **Noise levels:** σ = 10, 30, 50, and 60
- **Random seed:** 42
- **Frames evaluated:** Up to 85 frames per sequence, or all available frames if fewer than 85.

## 2. Result Files
| File | Description |
|---|---|
| `metrics_per_sequence.csv` | Evaluation metrics for individual video sequences. |
| `metrics_summary.csv` | Average evaluation metrics across the evaluated sequences. |
| `runtime_summary.csv` | Runtime measurements from the experiments. |
| `experiment_logs.zip` | Experiment logs collected from the individual sequence and noise-level folders. |

## 3. Evaluation Metrics
The experiments evaluate video denoising performance using:

- **PSNR-Y:** Luminance-based reconstruction quality.
- **SSIM-Y:** Luminance-based structural similarity.
- **LPIPS:** Perceptual similarity.
- **Temporal Warping Error:** Temporal consistency between consecutive frames.

## 4. Notes
The CSV files contain the quantitative results used for the project evaluation.

The experiment logs are included to provide additional information about the execution of the experiments.

The graphs and intermediate frame images are not included in this repository. They were retained separately as supporting experimental outputs.

For experiment setup and reproduction instructions, refer to the main repository `README.md`.

