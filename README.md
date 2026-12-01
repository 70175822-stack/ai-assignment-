# AI-101 ML Assignment — Three Data Modalities

| Field | Value |
|---|---|
| Name | Muhammad Junaid |
| Roll No. / SAP ID | 70175822 |
| Section | **TODO** |
| GitHub username | 70175822-stack |

## Graded tasks (one per pool)
| Pool | Task | Notebook | Report |
|---|---|---|---|
| A — Numerical | A2 Concrete Strength | [notebook](A2_Concrete_Strength/A2_notebook.ipynb) | [PDF](A2_Concrete_Strength/report/70175822_A2_Report.pdf) |
| B — Numerical + Text | B1 Fake Job Postings | [notebook](B1_Fake_Job_Postings/B1_notebook.ipynb) | [PDF](B1_Fake_Job_Postings/report/70175822_B1_Report.pdf) |
| C — Seq2Seq | C2 News Summarisation | [notebook](C2_News_Summarisation/C2_notebook.ipynb) | [PDF](C2_News_Summarisation/report/70175822_C2_Report.pdf) |

Bonus tasks: none.

## How to run
```bash
python -m venv venv && source venv/bin/activate     # Python 3.11
pip install -r requirements.txt
```
1. Read `data/README.md` inside each task folder and get the data.
2. `cd` into the task folder and run the notebook top to bottom (`jupyter nbconvert --to notebook --execute --inplace X_notebook.ipynb`).
3. **C2 needs a GPU** — run it on Google Colab (T4) or Kaggle; download the executed notebook and commit it.
4. Tables/figures land in `results/` and `figures/`; copy numbers into the report from there. Random seed = 42 everywhere.

AI use is disclosed in [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
