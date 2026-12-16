# LLM trial proposals for Differential Evolution

This pilot asks whether a large language model can generate useful numerical trial points in place of Differential Evolution (DE) mutation and crossover. Python evaluates each trial and keeps it if its score is at least as good as the current point's score. Qwen is the first model tested.

## Notebooks

| Notebook | What it shows |
|---|---|
| [DE_Sphere_Baseline.ipynb](DE_Sphere_Baseline.ipynb) | An introduction to classical DE and a convergence plot on 2D Sphere. |
| [DE_LLM_Score_Feedback.ipynb](DE_LLM_Score_Feedback.ipynb) | The main comparison on shifted 2D Sphere. It compares classical DE, donor averaging, and LLM proposals with and without score feedback. |

## Setup

From the repository root in WSL or another Linux shell:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open the repository in VS Code with the Python and Jupyter extensions. Select `.venv/bin/python` as the notebook kernel. Open the main notebook and click **Run All**. By default, it runs the two arithmetic methods offline.

## Run the LLM comparison

1. Create your own [Hugging Face access token](https://huggingface.co/settings/tokens) and enable **Make calls to Inference Providers**.
2. Run `cp -n .env.example .env` from the repository root and put your token in the `HF_TOKEN` field of `.env`. Keep that file local. `HF_MODEL` selects the model and defaults to `Qwen/Qwen3-Next-80B-A3B-Instruct`.
3. Set `USE_QWEN = True` in the first code cell of the main notebook and click **Run All**. Start with `SEEDS = (1,)` for up to 120 API calls. The default three seeds use up to 360 calls. Provider charges may apply.

## Read the plots

The top row shows how close the **best point** got to the goal. The bottom row tracks the **median score**, which describes a typical point. Lower is better in both rows. The point plots show the start, end, and goal for each seed. An invalid LLM proposal uses a request and skips the objective evaluation, so evaluation counts can differ across methods.

In the initial shifted-Sphere pilot, adding scores improved the final median relative to the coordinates-only LLM prompt on all three seeds. Classical DE or donor averaging still found the best individual solution on each seed in that run. The comparison used one model, a single goal, and three generations.
