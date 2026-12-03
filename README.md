# 🧠 HEAR: An EEG Foundation Model with Heterogeneous Electrode Adaptive Representation

<p align="center">
  <a href="https://arxiv.org/abs/2510.12515v1"><img src="https://img.shields.io/badge/arXiv-2510.12515-b31b1b.svg" alt="Paper"></a>
  <a href="https://github.com/OrangeP0P/eeg-arena"><img src="https://img.shields.io/badge/Evaluation-EEG--Arena-2ea44f.svg" alt="EEG-Arena"></a>
  <a href="https://eeg.fm/benchmarks/overall-performance/"><img src="https://img.shields.io/badge/HEAR-Results-f97316.svg" alt="HEAR Results"></a>
</p>

HEAR is an EEG foundation model designed for heterogeneous EEG devices with different electrode counts and layouts. The model was developed with **8,782 hours** of EEG recordings covering more than **150 electrode layouts** and a global dictionary of up to **1,132 electrodes** (the electrode dictionary has been integrated into [EEG-Arena](https://github.com/OrangeP0P/eeg-arena)).

## 📦 Pretrained Weights

The released checkpoints are included in this repository using the following structure:

```text
weights/
├── base/
│   └── checkpoint.pth
└── large/
    └── checkpoint-49.pth
```

## 🧩 Model Framework

<p align="center"><strong>🗺️ Global Channel Dictionary for Heterogeneous EEG Layouts</strong></p>

![Mapping heterogeneous electrode layouts into a global channel dictionary](assets/hear-global-channel-dictionary.png)

Electrode layouts from different datasets are matched against a global dictionary containing channel names, signal types, and canonical 3D coordinates.

<p align="center"><strong>🏗️ HEAR Model Architecture</strong></p>

![Overview of the HEAR model](assets/hear-model-framework.png)

Coordinate-based spatial embeddings are combined with temporal EEG tokens, temporal-slice channel attention captures interactions among the available electrodes, and pairwise spatial relationships guide Transformer attention.

## 🚀 Reproducing HEAR with EEG-Arena

HEAR has been integrated into [EEG-Arena](https://github.com/OrangeP0P/eeg-arena), which provides the model implementation, preprocessing pipelines, downstream datasets, fine-tuning code, and standardized evaluation configurations.

### 1️⃣ Prepare EEG-Arena

Follow the installation and dataset preparation instructions in the [EEG-Arena README](https://github.com/OrangeP0P/eeg-arena#-quick-start).

### 2️⃣ Copy the Checkpoints

Copy the HEAR checkpoints into the EEG-Arena weight directory:

```text
eeg-arena/
└── models/
    └── Weights/
        └── HEAR/
            ├── base/
            │   └── checkpoint.pth
            └── large/
                └── checkpoint-49.pth
```

### 3️⃣ Run the Official EEG-Arena Configurations

Run the `base` variant:

```bash
python run_batch_experiments.py \
  --config configs/protocol_i/eeg_fms/hear__base.json \
  --gpus 0 \
  --processes-per-gpu 1 \
  --output-dir ./experiments/output/hear_base
```

Run the `large` variant:

```bash
python run_batch_experiments.py \
  --config configs/protocol_i/eeg_fms/hear__large.json \
  --gpus 0 \
  --processes-per-gpu 1 \
  --output-dir ./experiments/output/hear_large
```

## 📖 Citation

If you find HEAR helpful for your research, please cite the following works:

```bibtex
@article{chen2025hear,
  title   = {HEAR: An EEG Foundation Model with Heterogeneous Electrode Adaptive Representation},
  author  = {Chen, Zhige and Qin, Chengxuan and You, Wenlong and Liu, Rui and Chu, Congying and Yang, Rui and Tan, Kay Chen and Wu, Jibin},
  journal = {arXiv preprint arXiv:2510.12515},
  year    = {2025}
}

@article{chen2026benchmarking,
  title   = {Benchmarking EEG Foundation Models at Scale: Lessons from 20,000 Evaluations},
  author  = {Chen, Zhige and Peng, Shu and Qin, Chengxuan and Liu, Rui and Yang, Rui and Tan, Kay Chen and Wu, Jibin},
  journal = {arXiv preprint arXiv:2609.32743},
  year    = {2026},
  doi     = {10.48550/arXiv.2609.32743}
}
```

