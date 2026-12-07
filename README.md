# OPF Control-Variable Selection (GNN-SHAP) — IEEE 118-Bus System

[![Live Dashboard Preview](https://img.shields.io/badge/📊_Explore_Interactive_Dashboard-Click_Here-blue?style=for-the-badge)](https://MohamedAbuella.github.io/opf-gnn-shap-control-selection-118bus/)

An Optimal Power Flow (OPF) problem involves numerous control variables (generator active powers and voltages, transformer taps, shunt VAR compensators), making optimization over the complete set computationally heavy. This repository adapts control-variable selection techniques to the **IEEE 118-bus transmission network** using **Graph Neural Networks (GNNs)** paired with **SHAP (GradientSHAP / Expected Gradients)**. A GNN surrogate captures the underlying physical grid topology to learn how controls drive voltage violations and generation costs, and Shapley values attribute outcomes to individual controls. The top-ranked controls are then fed into a standard OPF solver (SLSQP) and benchmarked against Tree-SHAP, sensitivity-based, random, and full control selections under multiple loading conditions.

## What is in this repository

| File | Purpose |
|---|---|
| `index.html` | The dashboard (results embedded, opens in any browser) |
| `opf_study.py` | Full study: pandapower network, graph construction, sampling, GNN training, GNN-SHAP ranking, OPF solves, comparison runs, dashboard generation |
| `diagnose_gnn_v1.py` | Diagnostic utility for GNN surrogate evaluation and training verification |
| `dashboard_template.html` | Dashboard template filled dynamically by `opf_study.py` |
| `results.json` | Raw results from the latest benchmark run |

## Dashboard

A load-level switch — corresponding to 1.0× and 1.2× nominal loading — and an experiment switch sit above the interactive tabs.

* **Overview:** an automated findings summary, voltage profiles before and after optimization, and generation costs by control set.
* **SHAP Importance:** mean |SHAP| share per control (combined, violation or cost target) and feature attribution summary plots.
* **OPF Runs:** constraint violation index per solver iteration, detailed results tables, and pandapower reference costs.
* **GNN-SHAP vs Baselines:** side-by-side rankings and cost/violation performance comparisons at equal subset sizes ($k$).
* **Method:** a concise overview of the GNN surrogate and explainable attribution pipeline.

Every chart can be downloaded as a PNG or PDF and every table exported as a text file using the control button at its bottom-right corner.

## Quick start

View the dashboard: open `index.html` locally in any browser (requires internet connection for Chart.js and jsPDF scripts), or explore the [live dashboard](https://MohamedAbuella.github.io/opf-gnn-shap-control-selection-118bus/).

Re-run the simulation pipeline locally:

```bash
git clone https://github.com/MohamedAbuella/opf-gnn-shap-control-selection-118bus.git
cd opf-gnn-shap-control-selection-118bus
pip install pandapower numpy scipy scikit-learn torch torch-geometric shap
python opf_study.py
```

This script executes the simulation pipeline and outputs `results.json` and `dashboard.html`. Rename `dashboard.html` to `index.html` to update the GitHub Pages deployment. Fixed random seeds ensure reproducibility, though minor numerical variations may occur across different PyTorch and library versions.

## Methodology

- **Network:** IEEE 118-bus system modeled via `pandapower.networks.case118()`.
- **Control Variables (134 total):** Includes active power generation settings and topological tap-changing transformers/control elements.
- **GNN Surrogate & SHAP Ranking:** Latin hypercube / Sobol samples across controls are evaluated via AC power flow. A Graph Neural Network (GNN) surrogate models the non-linear mapping from controls to network constraints and generation costs. GradientSHAP (Expected Gradients) attributes feature importance, capturing topological physics more effectively than standard tabular models.
- **OPF Solver:** SLSQP minimizes total generation cost subject to bus voltage bounds (0.90–1.10 pu), branch thermal limits, and generator operational limits, with only the selected subset of controls allowed to vary.
- **Compared Selections:** GNN-SHAP top-k, Tree-SHAP top-k, voltage sensitivity top-k, cost-augmented sensitivity top-k, random selections, and the complete control vector across multiple load scenarios.

### Experiments

1. **Top-k Control Selection (k = 12, 24, 36, 48):** Evaluates subset performance against full-space optimization.
2. **Augmented Control Groups (k + Active Power):** Assesses performance when generator active powers are fixed or combined with topological controls.
3. **Comparative Benchmarking:** Evaluates GNN-SHAP against traditional sensitivity analysis and Tree-SHAP under identical convergence constraints.

## Notes and limitations

- SHAP explains the GNN surrogate model rather than the exact non-linear AC OPF directly; surrogate $R^2$ performance metrics are reported in the dashboard.
- SLSQP solver iterations are capped (max 40 iterations), meaning larger or highly constrained sets may terminate prior to absolute convergence.
- Global SHAP importances reflect broad sample ranges, whereas traditional sensitivity metrics are local to the initial operating point.

## Relation to Previous Work

This implementation extends classical sensitivity-based control selection frameworks by integrating Graph Neural Networks and GradientSHAP to explicitly model transmission grid topology and non-linear interactions across larger-scale networks (IEEE 118-bus) compared to smaller benchmark systems.

## Citation

If you use or build upon the **GNN-SHAP framework, simulation code, or benchmark results** presented in this repository, please cite the primary methodology and results paper for this work:

> M. Abuella, *"Graph Neural Network Surrogates and GNN-SHAP for Control-Variable Selection in Optimal Power Flow,"* GitHub Repository, [https://github.com/MohamedAbuella/opf-gnn-shap-control-selection-118bus](https://github.com/MohamedAbuella/opf-gnn-shap-control-selection-118bus), 2026.

This work builds upon and extends the foundational concept of optimal control-variable selection for power system optimization. If you reference the **original core methodology** for effective control selection in OPF, please cite the base preprint:

> M. Abuella and C. J. Hatziadoniu, "Selection of Most Effective Control Variables for Solving Optimal Power Flow Using Sensitivity Analysis in Particle Swarm Algorithm," [arXiv:1601.04150](https://arxiv.org/abs/1601.04150), 2016.

## License

Released under the MIT License.

---
### XAI & Graph Learning for Optimal Power Flow (Research Suite)
Explore the companion repositories in this research series:
- [1. Classical Sensitivity + PSO (IEEE 30-Bus)](https://github.com/MohamedAbuella/opf-control-variable-selection)
- [2. Tree-SHAP Control Selection (IEEE 30-Bus)](https://github.com/MohamedAbuella/opf-shap-control-selection)
- [3. Tree-SHAP Control Selection (GB System)](https://github.com/MohamedAbuella/opf-shap-control-selection-gb)
- [4. Tree-SHAP Control Selection (IEEE 118-Bus)](https://github.com/MohamedAbuella/opf-tree-shap-control-selection-118bus/blob/main/README.md)
- [5. GNN-SHAP Control Selection (IEEE 118-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-control-selection-118bus)
- [6. Adaptive GNN-SHAP Control Selection (IEEE 118-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-adaptive-control-selection-118bus)
- [7. Adaptive GNN-SHAP Control Selection (IEEE 300-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-adaptive-control-selection-300bus)
- [8. Market-Merit-Preserving Adaptive Control Selection (IEEE 300-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-market-merit-adaptive-control-300bus/blob/main/README.md)
---
