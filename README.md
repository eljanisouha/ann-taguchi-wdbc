# ANN + Taguchi on WDBC – breast cancer classification

Jupyter notebook that tunes an ANN (MLP) with the Taguchi method (L9 and L18 designs) and evaluates it on the Wisconsin Diagnostic Breast Cancer dataset. Critical reproduction of Rahman et al. (2021), *PeerJ Computer Science* 7:e344.

## Files
| File / folder | Content |
|---|---|
| `ANN_Taguchi_WDBC.ipynb` | The notebook (13 sections, already executed) |
| `data/wdbc.data` | Dataset (UCI) |
| `results/` | All tables (CSV), figures (PNG) and `key_results.json` |
| `requirements.txt` | Library versions |
| `docs/` | Work plan, report sections (`docs/report/`) |
| `CONTRIBUTING.md` | How the team works with Git (in French) |
| `CHANGELOG.md` | History of result versions |

## Installation (Anaconda)
In *Anaconda Prompt*, from the project folder:
```bash
conda create -n ann_taguchi python=3.12 -y
conda activate ann_taguchi
pip install -r requirements.txt
jupyter notebook
```
Then open `ANN_Taguchi_WDBC.ipynb`.

## Run
*Kernel > Restart & Run All* (about 2–3 minutes the first time).

## Notes
- Results are reproducible: all seeds are fixed (settings in section 0 of the notebook).
- Heavy steps are cached in `.cache/`. **Delete this folder after changing any code or setting.**
- The 15 % test set is never used for tuning.
- Needs matplotlib ≥ 3.9 (hence the new environment). More help: `docs/INSTALL_detailed.md`.

## Team
| Member | Name | GitHub | Responsibility |
|---|---|---|---|
| 1 | | | Notebook and results (only person who edits the code) |
| 2 | | | Introduction, literature (ANN, Taguchi), references, front matter, final assembly |
| 3 | | | Literature (WDBC, article analysis), dataset, implementation |
| 4 | | | Methodology, experiments |
| 5 | | | Results, discussion, conclusion |
| 6 | | | PowerPoint |
