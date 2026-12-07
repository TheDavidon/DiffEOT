<h1 align="center">
  Efficient One-to-many Domain Translation<br>
  via Diffusive Entropic Optimal Transport
</h1>

<p align="center">
  <a href="https://openreview.net/pdf?id=lMokHneWkz"><img src="https://img.shields.io/badge/OpenReview-Paper-8C1B13" alt="Paper"></a>
  <a href="https://openreview.net/forum?id=lMokHneWkz"><img src="https://img.shields.io/badge/NeurIPS-2026-blue" alt="NeurIPS 2026"></a>
</p>

<p align="center">
  <a href="https://david-vaneev.me">David Vaneev</a><sup>1*</sup>,
  <a href="https://scholar.google.com/citations?user=1opT3A0AAAAJ&hl=en">Ivan Shchekotov</a><sup>2*</sup>,
  <a href="https://scholar.google.com/citations?user=zIl8Z3gAAAAJ&hl=en">Denis Rakitin</a><sup>1*</sup>,
  <a href="https://scholar.google.com/citations?user=7HU0UoUAAAAJ&hl=en">Dmitry Vetrov</a><sup>2</sup>
</p>

<p align="center">
  <sup>1</sup>HSE University &nbsp; <sup>2</sup>Constructor University
</p>

<p align="center">
  <sup>*</sup>Equal contribution
</p>

<hr>

<p align="center">
  <img src="assets/diffeot_vis.png" alt="Diffusive EOT overview: entropy of the transport plan is measured after a diffusion noising process" width="100%">
</p>

Official code for the paper **"Efficient One-to-many Domain Translation via Diffusive Entropic Optimal Transport"** (NeurIPS 2026).

> 🚧 **Code coming soon!** We are preparing a public release of training and evaluation code for DM-EOT.

## 📄 Abstract

Domain translation requires a delicate balance between realism, input-output alignment, and output diversity. Entropic optimal transport (EOT) provides a principled formulation of this trade-off, but its practical use remains challenging. Directly maximizing entropy of a stochastic transport plan requires evaluating log densities of generator-induced distributions, which scales poorly with dimension. In contrast, diffusion models make density information accessible in high dimensions through noising the corresponding distributions and approximating their score functions. In this work, we introduce the diffusive entropy regularizer that measures diversity after progressively noising the conditional output distribution, making the entropy term compatible with score estimation. The resulting **Diffusive EOT** retains the main theoretical guarantees of EOT: a unique solution, controllable diversity, and convergence to unregularized OT solution in the zero-regularization limit. We then introduce **DM-EOT**, a practical algorithm for approximately solving the Diffusive EOT that combines diffusion-based distribution matching with transport cost and diffusive entropy penalties. DM-EOT supports both fast one-step generation and higher-fidelity diffusion-based multi-step sampling. Both variants achieve comparable or superior performance on unpaired domain translation benchmarks among one-to-many baselines with comparable inference cost and diversity.

## 📌 Status

| Item | Status |
| --- | --- |
| 📄 Paper | Available on [OpenReview](https://openreview.net/forum?id=lMokHneWkz) (arXiv coming soon!) |
| 💻 Training / sampling code | Coming soon |
| 📦 Checkpoints | Coming soon |
