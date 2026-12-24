# Data Mining semester project

Two complete notebooks for the Data Mining course semester project (Ege University, Computer Engineering, 2026-27 Fall). Each follows the course steps: problem definition, data understanding, cleaning, leakage check, feature preparation, hypotheses, evaluation setup, classification, Apriori, comparison.

**Group members:** Arda Kılıç, Cemşit Robin Azizoğlu, Amir Amiri Tabat

| Folder | Notebook | Question | Final model, test result |
|---|---|---|---|
| `tcell/` | `TCell_NaiveMemory_v2.ipynb` | Can RNA alone tell whether a CD4 T cell is naive or memory, in a donor the model has never seen? Three sources, ten blood samples. | kNN on principal components: ROC AUC 0.975, accuracy 0.892 on 2,666 cells of two unseen donors |
| `tcell/` | `TCell_NaiveMemory.ipynb` (version 1) | The same question on one source with one donor. | kNN on principal components: ROC AUC 0.977, accuracy 0.929 on 382 test cells of the same sample |
| `reform-uk/` | `ReformUK_Final.ipynb` | In which constituencies did Reform UK finish in the top two at the 2024 UK general election? | Random forest: ROC AUC 0.976, accuracy 0.911 on the test seats |

Both notebooks are stored with their outputs, so they can be read on GitHub without running anything.

## Running a notebook

Each folder has its own pinned environment.

```bash
# single-cell notebooks (uv, Python 3.13, nothing installed into the base Python)
cd tcell
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -r requirements_tcell.txt
.venv/bin/jupyter notebook TCell_NaiveMemory_v2.ipynb     # Restart & Run All

# Reform UK notebook
cd reform-uk
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/jupyter notebook ReformUK_Final.ipynb
```

## Data

- **`tcell/`** builds its own dataset inside the notebook. Version 2 merges three sources: two public 10x Genomics CITE-seq runs (5k and 10k PBMCs with TotalSeq-B antibodies), the day-0 samples of eight donors from Hao et al. 2021 (GEO GSE164378), and Reactome gene sets. No data file is in this repository. The notebook downloads the files into `tcell/data/` on the first run (about 1.3 GB) and checks their SHA-256; later runs reuse a compact copy.
- **`reform-uk/`** carries its dataset inside the notebook (575 constituencies in England and Wales), with a checksum. The sources are listed in the notebook.

## Other files

- `reform-uk/cluster_views.png`: the clusters of section 9b drawn on two attributes and on the first two principal components.

## Notes

- Results quoted in the notebooks are those of the recorded runs with the pinned library versions.
- The limitations of each analysis are listed at the end of its notebook. For version 2 of the single-cell notebook the main ones are the label rule (cells the study's authors call cytotoxic CD4 cells get the label naive) and the small number of donors.
- AI tools were used in preparing these notebooks, as the course allows.
