# Data Mining semester project

Two complete notebooks for the Data Mining course semester project (Ege University, Computer Engineering, 2026-27 Fall). Each follows the course steps: problem definition, data understanding, cleaning, leakage check, feature preparation, hypotheses, evaluation setup, classification, Apriori, comparison.

**Group members:** Arda Kılıç, Cemşit Robin Azizoğlu, Amir Amiri Tabat

| Folder | Notebook | Question | Final model, test result |
|---|---|---|---|
| `tcell/` | `TCell_NaiveMemory.ipynb` | Can RNA alone tell whether a T cell is naive or memory? | kNN on principal components: ROC AUC 0.977, accuracy 0.929 on 382 test cells |
| `reform-uk/` | `ReformUK_Final.ipynb` | In which constituencies did Reform UK finish in the top two at the 2024 UK general election? | Random forest: ROC AUC 0.976, accuracy 0.911 on the test seats |

Both notebooks are stored with their outputs, so they can be read on GitHub without running anything.

## Running a notebook

Each folder has its own pinned environment.

```bash
# single-cell notebook
cd tcell
pip install -r requirements_tcell.txt        # or: conda env create -f environment_tcell.yml
jupyter notebook TCell_NaiveMemory.ipynb     # Restart & Run All

# Reform UK notebook
cd reform-uk
pip install -r requirements.txt              # or: conda env create -f environment.yml
jupyter notebook ReformUK_Final.ipynb
```

## Data

- **`tcell/`** builds its own dataset from two public 10x Genomics CITE-seq runs (5k and 10k PBMCs from a healthy donor with TotalSeq-B antibodies). The count files are not in this repository. The notebook downloads them into `tcell/data/` on the first run and checks their SHA-256.
- **`reform-uk/`** carries its dataset inside the notebook (575 constituencies in England and Wales), with a checksum. The sources are listed in the notebook.

## Other files

- `reform-uk/cluster_views.png`: the clusters of section 9b drawn on two attributes and on the first two principal components.

## Notes

- Results quoted in the notebooks are those of the recorded runs with the pinned library versions.
- The limitations of each analysis are listed at the end of its notebook. For the single-cell notebook the main ones are a single donor and a single run.
- AI tools were used in preparing these notebooks, as the course allows.
