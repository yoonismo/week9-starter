# Week 9 starter

Practice repository for **Week 9: Scientific Computing for Causal Inference**.
Full instructions: <https://yoonismo.github.io/causal-computing/week9.html>

## What is in here

| File | Purpose |
|---|---|
| `week9.ipynb` | The code from the Week 9 page, in the same order |
| `requirements.txt` | The packages the automatic check installs |
| `.github/workflows/ci.yml` | The automatic check: runs the notebook on GitHub's computer after every push |

## Before you start

Week 9 also uses `cvxpy` (convex optimization) and `joblib` (running repetitions on several cores, as in Week 8). Activate the course environment and install the packages (this works from any folder, and the ones you already have are skipped):

```bash
source ~/ECON481/.venv/bin/activate      # macOS
~\ECON481\.venv\Scripts\activate          # Windows (PowerShell)
uv pip install pandas causaldata statsmodels matplotlib scipy cvxpy joblib
```

Run only the `activate` line for your system.

All data sets come with the `causaldata` package. Part 2 times code on your computer, so your times will differ from the ones on the page.

## Steps

1. Click **Use this template** → **Create a new repository**, then clone your copy to your computer, as in Week 1 Lab 3.
2. Run `week9.ipynb` in order along with the Week 9 page.
3. Clear all outputs, then `git add`, `git commit` and `git push`. The **Actions** tab should turn green.
