# [ECAI 2025] POGM — Domain Generalization via Pareto Optimality Gradient Matching

Official code release for the ECAI 2025 paper: "Domain Generalization via Pareto Optimal Gradient Matching".

This repository contains the research implementation, training/sweep scripts and evaluation utilities used in the paper.

<a href="https://arxiv.org/abs/2507.14227"><img src="https://img.shields.io/badge/arxiv-2112.00719-red?style=for-the-badge"></a>

[Khoi Do](https://khoidoo.github.io/),
[Duong Nguyen](),
[Nam Khanh Le](),
[Quoc Viet Pham](),
[Binh-Son Hua](https://sonhua.github.io/),
[Won-Joo Hwang]()<br>

## TL;DR
- Implementations: POGM and comparison baselines implemented inside `domainbed/`.
- Training / sweep scripts: `bash/` and `domainbed_bash/` (examples for single-GPU and multi-GPU usage).
- Dataset download helpers: `bash/download_dataset.sh`.

## Quick start
These steps get you from a clean checkout to running a training job. Choose the shell/platform that matches your environment.

Unix / WSL / macOS

```bash
python3 -m venv .env
source .env/bin/activate
python -m pip install -U pip
pip install -r domainbed/requirements.txt
```

Windows (cmd.exe)

```cmd
python -m venv .env
.env\Scripts\activate
python -m pip install -U pip
pip install -r domainbed\requirements.txt
```

Notes
- We use the requirements listed in `domainbed/requirements.txt`. If you prefer conda, create a conda env and install the same packages.

## Downloading datasets
This repo includes a helper script to fetch common DG datasets. See `bash/download_dataset.sh`. Typical usage:

```bash
bash/bash_download_dataset.sh  # or run the script directly: bash/download_dataset.sh
```

Place datasets under `domainbed/data/` (the scripts and training module expect this layout).

## Running a single training run (example)
Here is a minimal example that mirrors the experiments used in the paper. The snippet below shows the Unix-style launch; we also provide a Windows equivalent.

Unix example (single GPU):

```bash
CUDA_VISIBLE_DEVICES=0 python -m domainbed.scripts.train \
    --data_dir ./domainbed/data/ \
    --dataset DomainNet \
    --algorithm POGM \
    --test_envs 0 \
    --output_dir ./train_output/exp_001 \
    --trial_seed 2 \
    --hparams_seed 0 \
    --seed 1176768576 \
    --hparams '{"batch_size": 32, "pogm_update": 1, "pogm_c": 0.5, "class_balanced": false, "data_augmentation": true, "lr": 5e-05, "meta_lr": 0.5, "nonlinear_classifier": false, "resnet18": false, "resnet_dropout": 0.0, "weight_decay": 0.0}' \
    --wandb \
    --steps 50000
```

Windows cmd example (set CUDA device then run):

```cmd
set CUDA_VISIBLE_DEVICES=0
python -m domainbed.scripts.train --data_dir .\domainbed\data\ --dataset DomainNet --algorithm POGM --test_envs 0 --output_dir .\train_output\exp_001 --trial_seed 2 --hparams_seed 0 --seed 1176768576 --hparams "{\"batch_size\": 32, \"pogm_update\": 1, \"pogm_c\": 0.5, \"class_balanced\": false, \"data_augmentation\": true, \"lr\": 5e-05, \"meta_lr\": 0.5, \"nonlinear_classifier\": false, \"resnet18\": false, \"resnet_dropout\": 0.0, \"weight_decay\": 0.0}" --wandb --steps 50000
```

Explanation of important flags
- `--data_dir`: path to dataset root.
- `--dataset`: dataset name (e.g., DomainNet, VLCS, OfficeHome).
- `--algorithm`: algorithm name implemented in `domainbed/algorithms.py` (POGM, POGM_T, ERM_T, Fish_T, Fishr_T, ...).
- `--test_envs`: environment(s) held out for testing.
- `--hparams`: JSON string of hyperparameters (learning rates, batch size, etc.). See `domainbed/hparams_registry.py` for defaults and available keys.

## Project layout (high level)
- `domainbed/` : core algorithm implementations, training scripts, dataset loaders and utilities.
    - `domainbed/scripts/train` : training entrypoint used above.
    - `domainbed/algorithms.py` : algorithm implementations (POGM, baselines and test variants).
    - `domainbed/hparams_registry.py` : default hyperparameters and parsing.
- `bash/`, `bash2/` : convenience scripts for sweeping and launching experiments (single and multi-GPU setups).
- `test/` : unit tests used for quick checks (run with pytest).

## Tests (quick smoke)
Run the project's tests to make sure the basic installation is healthy:

```bash
python -m pytest -q
```

If you only want dataset-related checks, inspect `test/test_datasets.py`.

## WandB logging
The training script supports WandB tracking via the `--wandb` flag. Use this to sync runs to your WandB project. If you don't want remote logging, omit the flag.

## Algorithms included
- POGM — our proposed algorithm used in the paper.
- POGM_T — test variant with extra logging and gradient diagnostics (angle and norm tracking).
- ERM_T, Fish_T, Fishr_T — baseline/test variants with diagnostics where applicable.

## Reproducing experiments and sweeps
- Use the scripts in `bash/` and `bash2/` for the exact sweep commands we used in the paper. They wrap the Python training entrypoint and set environment variables / seeds for replicability.

## Troubleshooting
- GPU not found / CUDA errors: ensure CUDA toolkit and matching PyTorch + CUDA build are installed. Check `python -c "import torch; print(torch.cuda.is_available())"`.
- Package errors: double-check you installed `domainbed/requirements.txt` in the environment you're using.
- Dataset errors: ensure the expected dataset directory structure exists under `domainbed/data/`.

If you run into an issue not covered here, please open an issue with reproduction steps and environment details.

## Contributing
Contributions are welcome. If you add code or experiments, please follow the repository style and add tests where feasible. See `CONTRIBUTING.md` for the preferred workflow.

## Citation
If you use this code in your research, please cite:

```
@misc{do2025domaingeneralizationparetooptimal,
    title={Domain Generalization via Pareto Optimal Gradient Matching},
    author={Khoi Do and Duong Nguyen and Nam-Khanh Le and Quoc-Viet Pham and Binh-Son Hua and Won-Joo Hwang},
    year={2025},
    eprint={2507.14227},
    archivePrefix={arXiv},
    primaryClass={cs.LG},
    url={https://arxiv.org/abs/2507.14227}
}
```

## License
This project is released under the terms of the LICENSE file in the repository root.
