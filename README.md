# Neural Stimulation Analysis

Analysis and visualization of physiological responses to
neural stimulation.

## Interactive notebooks

### Katahara et al. (2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dariodematties/Neural-Stimulation-Analysis/blob/main/Katahara2026.ipynb)

### [Temporal JEPA](Temporal_JEPA.ipynb)

Train and compare baseline and regularized models, then explore the learned representations.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dariodematties/Neural-Stimulation-Analysis/blob/main/Temporal_JEPA.ipynb)

### [Physiological statistics](Physiological_statistics.ipynb)

Compare PCA projections, clustering and classification using the mean and standard deviation of each signal over 64 beats.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dariodematties/Neural-Stimulation-Analysis/blob/main/Physiological_statistics.ipynb)

## Dataset

The dataset contains beat-by-beat cardiovascular measurements
from 18 participants undergoing transcutaneous auricular
vagus nerve stimulation (taVNS).

### Experimental phases

- Pre — Baseline
- Stim — Stimulation
- Post — Recovery

### Physiological variables

- RRI — R-R interval (ms)
- SBP — Systolic blood pressure (mmHg)
- PAT — Pulse arrival time (ms)

## Running online

Choose the **Open in Colab** button for your notebook.

For **Katahara et al. (2026)** and **Temporal JEPA**, select **Runtime > Run all**.

For **Physiological statistics**, add a code cell at the top of the notebook
and run it once in a fresh Colab runtime before running the analysis.

```python
!git clone --depth 1 https://github.com/dariodematties/Neural-Stimulation-Analysis.git /content/Neural-Stimulation-Analysis
%cd /content/Neural-Stimulation-Analysis
```

The repository includes `physiology/data/windows.csv`, so you can run this
analysis without training JEPA first.

## Running locally

Install the dependencies and launch JupyterLab.

    pip install -r requirements.txt
    jupyter lab Katahara2026.ipynb

## References

Katahara Y., Iijima A., and Tainaka K. (2026).

Acute transcutaneous auricular vagus nerve stimulation is
associated with lower baroreflex sensitivity without detectable
Mayer-wave coherence change: an exploratory study.

Scientific Reports.

## License

The original dataset is distributed under CC BY 4.0.

See the dataset directory for attribution and licensing details.
