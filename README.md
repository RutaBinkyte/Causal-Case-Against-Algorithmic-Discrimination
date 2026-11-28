# Causal-Case-Against-Algorithmic-Discrimination

The Causal Case Against Algorithmic Discrimination: companion notebook

Code for the paper *"The Causal Case Against Algorithmic Discrimination: A Framework for Fairness Auditing in Law"* by Ruta Binkyte (DFKI), Ljupcho Grozdanovski (University of Liège), and Sami Zhioua (University of Doha for Science and Technology). Preprint: arXiv:2207.04053.

The single notebook, Mediation_Analysis_for_Fairness_DeltaAlg_Extension.ipynb, reproduces all experiments, estimates, and figures in the paper:

Sections 1–6: mediation analysis. A synthetic hiring scenario (sensitive attribute, confounder, two mediators) in which statistical parity is compared with the total, natural direct, and natural indirect effects.

Section 7: Δalg black-box audit. The total effect of the sensitive attribute on historical human decisions (TE_Y) is compared with its total effect on algorithmic predictions (TE_Ŷ), with Δalg = TE_Ŷ − TE_Y, for several example predictors, each classified in the Δalg taxonomy.

All data are synthetic and generated inside the notebook with fixed random seeds, so no dataset download is needed.

# How to use

Requires Python 3.9 or newer.

```bash
git clone https://github.com/RutaBinkyte/Causal-Case-Against-Algorithmic-Discrimination.git
cd Causal-Case-Against-Algorithmic-Discrimination
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy pandas statsmodels matplotlib jupyter
jupyter notebook Mediation_Analysis_for_Fairness_DeltaAlg_Extension.ipynb
```
