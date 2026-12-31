# active-learning-virtual-screening
Closed-loop Active Learning (UCB) pipeline using RDKit and Random Forest uncertainty estimation to accelerate virtual screening on the ESOL solubility benchmark.
# Active Learning for Cost-Efficient Virtual Screening

A lightweight, closed-loop **Active Learning (AL)** pipeline that demonstrates how uncertainty-guided prioritization reduces experimental and computational screening budgets in molecular discovery.

Evaluated on the **ESOL (Delaney)** aqueous solubility benchmark (1,128 molecules), the workflow compares **Upper Confidence Bound (UCB)** Active Learning against random selection to measure how quickly each strategy discovers the **top 10% most soluble candidates (hits)**.

---

## Key Results

![Active Learning vs Random Screening](al_vs_random.png)

At a testing budget of **330 molecules (~29% of the 1,128-molecule library)**:
* **Active Learning (UCB):** Discovered **~95 of 114 top-10% hits (~83% recall)**
* **Random Selection (Baseline):** Discovered **~32 of 114 top-10% hits (~28% recall)**
* **Impact:** Nearly **3× higher hit recovery** under the exact same evaluation budget.

---

## Methodology

1. **Molecular Representation:** SMILES strings are encoded into **1024-bit Morgan Fingerprints (ECFP4, radius = 2)** via `RDKit` (`rdFingerprintGenerator`).
2. **Surrogate Model & Uncertainty:** A **Random Forest Regressor (50 decision trees)** predicts aqueous solubility (log S). Epistemic uncertainty ($\sigma$) is estimated directly from the standard deviation across individual tree predictions.
3. **Acquisition Function (UCB):** At each iteration, unlabeled candidates are ranked using:
   $$\text{Score}(x) = \mu(x) + \beta \cdot \sigma(x) \quad (\beta = 1.0)$$
   balancing **exploitation** (high predicted solubility $\mu$) and **exploration** (high model uncertainty $\sigma$).
4. **Iterative Loop:** Starting from **30 random seed molecules**, the pipeline queries batches of **20 molecules** across **15 iterations**, updating and retraining the surrogate at each step.

---

## Repository Contents

* `Active_Learning_for_Virtual_Screening.ipynb` — Complete, runnable Google Colab notebook.
* `Final-Active-Learning-for-Cost-Efficient-Virtual-Screening.pdf` — 9-slide technical presentation deck covering motivation, workflow, results, and conceptual transfer to MLIPs.
* `al_vs_random.png` — Hit-recovery comparison plot (Active Learning vs. Random Baseline).

---

## Tech Stack
`Python` | `RDKit` | `scikit-learn` | `NumPy` | `Pandas` | `Matplotlib`

## Planned Extensions
* **Statistical Rigor:** Multi-seed evaluation (5–10 seeds) with mean hit-recovery curves and standard deviation bands.
* **Batch Diversity:** Tanimoto similarity clustering / MaxMin picking to prevent selecting structurally redundant analogs.
* **Multi-Parameter Optimization (MPO):** Joint optimization of solubility, lipophilicity (logP), and synthetic accessibility (SA Score).

## References
* Delaney, J. S. (2004). *ESOL: Estimating Aqueous Solubility Directly from Molecular Structure.* J. Chem. Inf. Comput. Sci.
* Clevert, D.-A. et al., Eds. (2025). *AI in Drug Discovery.* Lecture Notes in Computer Science 14894, Springer Nature (Open Access, CC BY 4.0).
