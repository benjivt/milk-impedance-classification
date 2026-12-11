# Machine Learning–Based Classification of Electrochemical Fingerprints of Controlled Ionic Perturbations in Bovine Milk

Data and analysis code for the manuscript of the same title. The manuscript is under review, and a citation will be added here when it is published.

## What's here

| Path | Contents |
|---|---|
| `Final Impedance Data Milk Analysis - LORO baseline.ipynb` | The full analysis. It is saved with its outputs, so the results and figures can be read without running anything. |
| `Datasets/` | Impedance spectra for the 10 cows, plus baseline milk composition. |
| `requirements.txt` | Package versions used to produce the saved outputs. |

## The data

Milk from 10 Holstein cows was measured under 4 conditions: intact, EDTA, 2 mg NaCl and 4 mg NaCl. Each condition was measured in triplicate, for 120 spectra in total. Each spectrum covers 61 log-spaced frequencies from 1 Hz to 1 MHz.

Each cow has its own folder, named by its sample number. The notebook refers to the cows as Cow 1 to Cow 10:

| Folder | 34 | 35 | 36 | 37 | 44 | 46 | 47 | 48 | 50 | 51 |
|---|---|---|---|---|---|---|---|---|---|---|
| Notebook label | Cow 1 | Cow 2 | Cow 3 | Cow 4 | Cow 5 | Cow 6 | Cow 7 | Cow 8 | Cow 9 | Cow 10 |

Each folder holds these files for every scan:

- **`<condition> <replicate>.csv`**: the exported spectrum, with frequency, \|Z\|, Zre, Zim and phase for each point. These are the files the notebook reads.
- **`.par` and `.par.psbd`**: the raw files saved by the potentiostat software, included for completeness.

One spectrum, Cow 3's `Intact milk 2.csv`, stopped after 41 of the 61 frequencies. The notebook detects it and excludes it, so the analysis uses 119 spectra.

`Datasets/pH and SCC.csv` has the baseline composition of each cow's intact milk: fat, protein, somatic cell count (SCC, in thousands of cells/mL), lactose, other solids (O.S.) and pH. It is used only for the correlation plot (Figure 5). None of these values go into any model.

## Running the analysis

1. Install Python 3.10, then the packages:

   ```
   pip install -r requirements.txt
   ```

2. Open the notebook from this folder, so that `Datasets/` sits next to it:

   ```
   jupyter lab "Final Impedance Data Milk Analysis - LORO baseline.ipynb"
   ```

3. Run all cells from the top. The run takes about two minutes. It writes Figures 3, 4 and 6 as PNG and PDF files to the same folder.

All randomness is seeded, so a rerun with the same package versions reproduces the saved numbers.

## How the analysis works

Every model is evaluated with Leave-One-Cow-Out cross-validation. All spectra from one cow are held out together, and the scaler is fitted on the other nine cows only.

1. **Baseline.** On the raw spectra, the 4-class models perform at chance, because differences between cows are much larger than the treatment effect.
2. **Ratio normalization.** Each spectrum is divided by its cow's intact-milk baseline. An intact replicate is divided by the mean of that cow's *other* intact replicates, so no spectrum is part of its own baseline.
3. **Band features.** Each normalized spectrum is summarized as 11 features: the mean and standard deviation in a low, mid and high frequency band, plus five whole-spectrum features.
4. **Binary classification.** k-NN, SVM, logistic regression and random forest are trained on these features to separate intact from perturbed milk.

The notebook also includes nested cross-validation for model choice, bootstrap confidence intervals over cows, a comparison with and without an LDA projection, a comparison of conventional and cow-grouped validation, and a sensitivity check on one outlier.

Section 7 of the notebook summarizes the findings.
