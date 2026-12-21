# ANN + Taguchi on WDBC - code deliverable (Jupyter notebook)

Critical reproduction of Rahman et al. (2021), *PeerJ Computer Science* 7:e344.

## Contents
| File / folder | Description |
|---|---|
| `ANN_Taguchi_WDBC.ipynb` | The complete notebook (already executed: outputs are visible). 13 numbered sections. |
| `data/wdbc.data` | WDBC dataset (UCI). If missing, the notebook falls back to `sklearn.datasets.load_breast_cancer` (same data). |
| `results/` | Every table (CSV) and figure (PNG) produced by the notebook, named after the report section they feed (`table_7_1_...`, `fig_7_5_...`). `key_results.json` collects the key numbers. |
| `requirements.txt` | Exact library versions used (`environment.txt` in `results/` lists the same). |

## Installation
These steps assume **Anaconda (or Miniconda) installed locally** and the project folder `projet_notebook_membre1/` unzipped anywhere on your computer.

**1. Open a terminal in the project folder.**
Windows: open **Anaconda Prompt** (Start menu), then `cd` to the folder, e.g. `cd C:\Users\you\Documents\projet_notebook_membre1`.
macOS / Linux: open a terminal and `cd` to the folder.

**2. Create a dedicated environment** (recommended: a fresh environment avoids version conflicts with your base installation).
```bash
conda create -n ann_taguchi python=3.12 -y
conda activate ann_taguchi
```

**3. Install the libraries** (with the environment activated; `pip` installs into it).
```bash
pip install -r requirements.txt
```
* If an exact version in `requirements.txt` is not found, replace `==` by `>=` in that file and run the command again.
* The notebook was tested with the exact versions of `requirements.txt` (Python 3.12). Two hard minimums are known: **matplotlib 3.9** (`boxplot(tick_labels=...)`) and scipy 1.7 (`binomtest`). Older Anaconda installations often ship an older matplotlib, which is why a fresh environment is recommended.
* Conda alternative: `conda install numpy pandas scipy scikit-learn matplotlib seaborn notebook ipykernel -y`.

**4. Make the environment available to Jupyter.**
```bash
python -m ipykernel install --user --name ann_taguchi --display-name "Python (ann_taguchi)"
```

**5. Start Jupyter and open the notebook.**
```bash
jupyter notebook
```
Your browser opens the file list: click **`ANN_Taguchi_WDBC.ipynb`**. (With **Anaconda Navigator** instead: select the environment `ann_taguchi` in the top menu, click **Launch** under *Notebook*, then open the file.)

**6. Select the right kernel.** In the notebook menu: *Kernel > Change kernel > Python (ann_taguchi)*. The kernel name is shown at the top right.

> Open the notebook **from the project folder**: the notebook reads `data/wdbc.data` and writes into `results/` using relative paths, so these two folders must sit next to the `.ipynb` file.

## Execution
*Kernel > Restart & Run All.*
* First run: about 2 to 3 minutes on a single CPU core.
* Heavy steps are cached in `.cache/` (created automatically): later runs take seconds. **Delete `.cache/` after changing any code or setting** (or set `USE_CACHE = False` in section 0).
* All settings (seeds, split sizes, number of repetitions) are in section 0.

## Troubleshooting
| Symptom | Cause and fix |
|---|---|
| `ModuleNotFoundError: No module named 'sklearn'` (or seaborn, scipy...) | The notebook runs on the wrong kernel. *Kernel > Change kernel > Python (ann_taguchi)*, then re-run. |
| `boxplot() got an unexpected keyword argument 'tick_labels'` | matplotlib is older than 3.9. Run `pip install -U matplotlib` in the activated environment and restart the kernel. |
| Message `data file not found -> using sklearn.datasets.load_breast_cancer` | The notebook was opened from another folder, so `data/wdbc.data` was not found and the scikit-learn copy of WDBC was used instead. It is the same dataset but identical numbers are not guaranteed: keep `data/` next to the `.ipynb` file and restart. |
| Results differ slightly from `results/` | Different library versions. Use the same versions as in `requirements.txt` (`results/environment.txt` lists them), or keep the delivered `results/` for the report. |
| Numbers do not change after editing the code | The cache is serving old results. Delete the `.cache/` folder (or set `USE_CACHE = False`) and re-run. |
| `pip` cannot find an exact version | Relax `==` to `>=` in `requirements.txt`, or create the environment with Python 3.12 as in step 2. |

## Reproducibility
All random sources are seeded. The same library versions give identical numbers. Different scikit-learn/NumPy versions can change the last decimals; in that case use the numbers in `results/` of the delivered run consistently throughout the report.

## Method in one paragraph
Stratified hold-out test set (15 %, never used for tuning). Hyperparameters of a one-hidden-layer MLP are tuned with a Taguchi L9(3^4) design (4 factors x 3 levels, 10 seeds per trial, S/N "larger is better"), followed by response table, ANOVA, prediction and confirmation. The optimum is evaluated on the test set (30 seeds) with Accuracy, Precision, Recall, F1, confusion matrix and ROC-AUC, and compared with a default MLP (Wilcoxon, McNemar, 10-fold CV). The article's 10-20 neuron sweep is replicated with repetitions, and an extended L18 design adds more factors with a real error term.
