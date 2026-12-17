# Business Information Systems — Exam Call 18.12.2026
**Patient Treatment in Emergency Department — Process Mining Analysis**

## Repository Contents
- `01_Filtering.ipynb` (Blocks 1–6): XES standardization, batch-event collapsing, clinical vital-sign sanitization, completeness check, variant-filtering evaluation, and clean log export.
- `02_Analysis.ipynb` (Blocks 1–10): Variant Analysis (Pareto), Performance & Rework Analysis, Process Discovery (Median Performance DFG, Inductive Miner Top-K optimization & Optimal Petri Net `IM Top-15`), Conformance Checking (Rule-Based `R1–R5` & Exact Alignments), Pattern-Based Feature Generation ($\varphi$), and Process Improvements.
- `requirements.txt`: Python 3.12 dependencies (`pm4py`, `pandas`, `scipy`, `matplotlib`, `seaborn`).

## Note
All notebook cells are pre-executed with outputs and charts saved inline. To re-run locally, place `dataset_for_exam.csv` (from the course Ariel page) in the same directory and execute `01_Filtering.ipynb` followed by `02_Analysis.ipynb`.
