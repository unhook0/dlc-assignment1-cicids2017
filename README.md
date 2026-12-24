# Intrusion detection on CIC-IDS2017

Assignment 1, Deep Learning in Cybersecurity (DLC), Astana IT University

- **Student:** Dinmukhamed Nurlan
- **Group:** CS-2404

Binary detection (benign vs attack) with a leak-free split. Logistic Regression, LightGBM and a residual PyTorch MLP are compared on the same data, then tested on web attacks they never saw.

## Files

- [Report (PDF)](Assignment1_DLC_Completed.pdf), also as [Word](Microsoft%20Word%20formats/Assignment1_DLC_Completed.docx)
- [Notebook with all outputs](Microsoft%20Word%20formats/DLC_Assignment1_Notebook.ipynb)

## Results on the held-out test split

Mean ± std over seeds 42, 1024 and 2026 (Logistic Regression is deterministic).

| Model | PR-AUC | Recall | FPR | PR-AUC on unseen web attacks |
|---|---|---|---|---|
| Logistic Regression | 0.9632 | 0.8683 | 0.0088 | 0.0568 |
| LightGBM | 0.9997 ± 0.0000 | 0.9959 ± 0.0000 | 0.0012 ± 0.0001 | 0.8814 ± 0.0035 |
| ResMLP | 0.9983 ± 0.0002 | 0.9821 ± 0.0042 | 0.0008 ± 0.0001 | 0.7014 ± 0.0552 |

The test split is easy because it comes from the same capture days as training. The limitations, including a timestamp bug on Monday that isn't fixed in the code, are listed in the report.

## How to run

1. Get `GeneratedLabelledFlows.zip` of CIC-IDS2017 from [UNB](https://www.unb.ca/cic/datasets/ids-2017.html) and unpack the 8 CSV files into one folder. The dataset isn't in this repository.
2. `pip install -r requirements.txt` (Python 3.12, I used the CUDA 12.4 build of PyTorch).
3. Set the environment variable `CICIDS_DIR` to that folder and run all cells. It needs about 16 GB of RAM.

## Generative AI disclosure

Claude Code (Anthropic) wrote the notebook code, ran the experiments and drafted the explanations and the report from the assignment sheet.

## Dataset reference

I. Sharafaldin, A. H. Lashkari, A. A. Ghorbani, "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization", ICISSP 2018.
