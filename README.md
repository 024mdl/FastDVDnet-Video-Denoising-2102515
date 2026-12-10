# FastDVDnet-Video-Denoising-2102515
**Reproducing and Evaluating FastDVDnet for Video Denoising**

Digital Video Processing (2102515)

## 1. Project Overview
This project reproduces and evaluates the pretrained FastDVDnet model for video denoising.

The experiments investigate the model's performance on video sequences corrupted by additive Gaussian noise at different noise levels. The pretrained model is evaluated without additional training or fine-tuning.

The evaluation considers both image quality and temporal consistency.

## 2. Model
- **Model:** FastDVDnet
- **Original implementation:** [FastDVDnet official repository](https://github.com/m-tassano/fastdvdnet)
- **Model weights:** Pretrained `model.pth`
- **Training:** No additional training or fine-tuning
- **Source commit:** `c8fdf6182a0340e89dd18f5df25b47337cbede6f`

## 3. Dataset
The experiments use eight video sequences from the Set8 dataset:

| Source | Sequences |
|---|---|
| GoPro | hypersmooth, motorbike, rafting, snowboard |
| DERF | park_joy, sunflower, touchdown, tractor |

The dataset files are not included in this repository. Users must obtain the required video sequences separately.

The original experiment used the following archives in Google Drive:

- `test_sequences-20261023T050921Z-1-002.zip`
- `derf_540p_seqs-001.zip`

The GoPro archive contains a nested `gopro_540p.zip`.

The experiments evaluate up to the first 85 frames of each sequence, or all available frames when fewer than 85 frames are available.

## 4. Experimental Configuration
| Parameter | Setting |
|---|---|
| Noise type | Additive Gaussian noise |
| Noise levels | σ = 10, 30, 50, 60 |
| Random seed | 42 |
| Dataset | Set8 |
| Maximum frames | 85 per sequence |
| Model | Pretrained FastDVDnet |

Noise levels σ = 10, 30, and 50 are the primary evaluation settings. σ = 60 is used for an additional sensitivity experiment.

The experiment configuration is also provided in `configs/experiment_config.yaml`.

## 5. Evaluation Metrics
The following metrics are used:

- **PSNR-Y:** Measures reconstruction quality using the luminance component.
- **SSIM-Y:** Measures structural similarity using the luminance component.
- **LPIPS:** Measures perceptual similarity.
- **Temporal Warping Error:** Evaluates temporal consistency between consecutive frames.

## 6. Repository Structure
```text
FastDVDnet-Video-Denoising-2102515/
│
├── configs/
│   └── experiment_config.yaml
│
├── notebooks/
│   └── 515_termproject.ipynb
│
├── results/
│   ├── README.md
│   ├── metrics_per_sequence.csv
│   ├── metrics_summary.csv
│   ├── runtime_summary.csv
│   └── experiment_logs.zip
│
├── requirements.txt
├── LICENSE
└── README.md
```

## 7. Environment
The experiments were conducted using Google Colab.

Recorded environment:

- Python 3.13.18
- PyTorch 2.14.1+cu130
- NVIDIA Tesla T4 GPU

The package versions recorded during the experiment are provided in `requirements.txt`.

## 8. How to Reproduce the Experiments
### Step 1: Obtain the dataset
Obtain the eight Set8 video sequences and prepare the required ZIP archives.

The dataset is not distributed with this repository.

### Step 2: Open the notebook
Open:

`notebooks/515_termproject_thisone.ipynb`

in Google Colab.

### Step 3: Prepare Google Drive
Upload the required dataset ZIP archives to the root of your Google Drive (`MyDrive`).

The original experiment used the archive filenames listed in Section 3.

### Step 4: Configure the environment
Use a Google Colab GPU runtime and follow the notebook's setup cells to install dependencies, obtain the FastDVDnet source code, and load the pretrained model weights.

### Step 5: Run the experiments
Execute the notebook cells in order, from the dataset preparation section through the evaluation and result-generation sections.

The notebook contains the experiment configuration, denoising procedure, metric evaluation, and visualization code.

## 9. Results
The quantitative results are provided in the `results/` directory:

- `metrics_per_sequence.csv`
- `metrics_summary.csv`
- `runtime_summary.csv`
- `experiment_logs.zip`

These files contain the recorded evaluation metrics, runtime measurements, and experiment logs.

## 10. Acknowledgements
This project uses the FastDVDnet implementation and pretrained model developed by Tassano et al.

Original paper:

Tassano, M., Delon, J., and Veit, T. "FastDVDnet: Towards Real-Time Deep Video Denoising Without Flow Estimation." Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2020.

Original implementation: https://github.com/m-tassano/fastdvdnet

Please refer to the original repository for its licensing terms and pretrained model information.
