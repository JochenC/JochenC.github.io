---
title: "Synthetic Grids, Real Physics: Learning Foundation Models for Power Systems"
collection: talks
type: "Invited Talk"
permalink: /talks/2026-10-29-gridfm-porto-synthetic-grids-real-physics
venue: "GridFM Workshop"
date: 2026-10-29
location: "Porto, Portugal"
---

At the GridFM Workshop in Porto, I discussed the role of **synthetic data and physical feasibility** in developing foundation models for power systems. Starting from supervised surrogate modelling and self-supervised learning, the talk examined why models must generalise beyond historical operating conditions to unseen grid states, topologies, and contingencies. I distinguished four sources of training data: standard benchmark grids, reconstructed grids, synthetic grids and data, and real observations.

I presented work within the AI-EFFECT project on the open-source [Power Grid Data Synthesizer](https://github.com/TU-Delft-AI-Energy-Lab/power-grid-synthesizer), which brings together synthetic network generation, electrical parameter and operating-condition generation, and tools for validation and integration with existing power system software. The presentation contrasted historical and importance sampling for fine-tuning with generic sampling for pre-training, highlighting the curse of dimensionality and the need to respect physical constraints.

Building on earlier research with Al-Amin Bugaje and Goran Strbac on generating diverse, feasible operating conditions, I discussed the importance of data coverage rather than dataset size alone. Future directions include integrating time-series sampling and AC power flow solvers, and evaluating the benefits of synthetic data for grid foundation models.

Slides:  
<iframe src="https://JochenC.github.io/files/Jochen%20Cremer%20data%2029-10-2026%20short.pdf" width="100%" height="600px">
    This browser does not support PDFs. Please download the PDF to view it: 
    <a href="https://JochenC.github.io/files/Jochen%20Cremer%20data%2029-10-2026%20short.pdf">Download PDF</a>.
</iframe>
