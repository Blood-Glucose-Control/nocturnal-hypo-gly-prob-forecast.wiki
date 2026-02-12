# Setting up your project

## Ubuntu Instructions

### Local repo

This just creates a local version of this repository so you can start making your own changes.

1. In your local terminal, navigate to your desired project directory.
2. Run the following command: `git clone https://github.com/Blood-Glucose-Control/nocturnal-hypo-gly-prob-forecast.git`

### Local environment

This ensures that everyone is working with the same tools and that the code you write will run on everyone else's machine, including our model training servers.

#### Option A: Model-specific environment (recommended)

Different models require different versions of `transformers` and other packages, so we use **separate virtual environments per model**. All dependency definitions live in `pyproject.toml` as optional dependency groups.

To set up an environment for the model you're working on:

```bash
source scripts/setup_model_env.sh <model>
```

For example:

```bash
source scripts/setup_model_env.sh ttm       # TTM (granite-tsfm + transformers)
source scripts/setup_model_env.sh sundial    # Sundial (transformers==4.40.1)
```

This will:
- Create a new venv at `.venvs/<model>/` (first time only)
- Install the shared project dependencies **and** the model-specific packages
- Install the project as an editable package (so everything under `/src/` is importable)
- Activate the environment

To switch models:

```bash
deactivate
source scripts/setup_model_env.sh sundial
```

To rebuild after dependency changes in `pyproject.toml`:

```bash
rm -rf .venvs/ttm
source scripts/setup_model_env.sh ttm
```

The key line in the script is `pip install -e ".[$MODEL]"`. The `.` tells pip to install the package from the current directory — it finds `pyproject.toml` and reads the dependencies. `-e` makes it an editable install so code changes are reflected without reinstalling. `[$MODEL]` tells pip which optional dependency group to include on top of the base dependencies.

To see which models are available, check the `[project.optional-dependencies]` section in `pyproject.toml`.

#### Option B: Base environment only

If you're working on shared code (data loaders, evaluation, etc.) and don't need a specific model:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e .
```

> **NOTE:** If you're using a custom venv name, please ensure it's added to `.gitignore` and not pushed to the repo.

#### Adding a new model environment

1. Install the model's dependencies in a scratch environment
2. Check what `transformers` version it needs: `pip show transformers`
3. Add an entry under `[project.optional-dependencies]` in `pyproject.toml`
4. Run `source scripts/setup_model_env.sh <new-model>` to create the environment

#### SLURM jobs

Activate the correct environment in your job script:

```bash
#!/bin/bash
#SBATCH --job-name=ttm-finetune
#SBATCH --gres=gpu:2

source .venvs/ttm/bin/activate
python train.py --model ttm --config configs/ttm.yaml
```

Congratulations! You're ready to start contributing to our project.

## Pull Requests

Please run pre-commit and resolve any errors before making a PR.

### Run pre-commit

```bash
pre-commit run --all-files
```

### Testing

```bash
pytest -v
```
