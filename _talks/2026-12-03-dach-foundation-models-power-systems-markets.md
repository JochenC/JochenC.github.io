---
title: "Towards Foundation Models for Power Systems and Electricity Markets"
collection: talks
type: "Invited Talk"
permalink: /talks/2026-12-03-dach-foundation-models-power-systems-markets
venue: "DACH Power System Professor Seminar, RWTH Aachen University"
date: 2026-12-03
location: "Aachen, Germany"
---

At the DACH Power System Professor Seminar at RWTH Aachen, I presented our research on the transition from task-specific machine learning models towards foundation models for power systems and electricity markets. Power systems combine known physical laws, complex graph structures, uncertainty and non-stationarity, making generalization across operating conditions and network topologies particularly challenging.

I discussed supervised surrogate models for dynamic security assessment and the potential of self-supervised learning to develop reusable representations. Examples from our research included **PriceFM** for probabilistic day-ahead electricity price forecasting, **OrderFusion** for learning from intraday order books, and tabular foundation models for dynamic security assessment. These examples illustrated how different data modalities and domain structures motivate different learning architectures.

The talk also examined emerging graph foundation models and the design of pre-training tasks based on bus, temporal and edge reconstruction. I highlighted the importance of scalable synthetic data generation, including our [Power Grid Data Synthesizer](https://power-grid-synthesizer.readthedocs.io), and the role of AI-EFFECT in testing and benchmarking. The central question was how to combine the advantages of specialized, physics-aware models with the broader transferability of foundation models.

Slides:
<iframe src="https://JochenC.github.io/files/Jochen%20Cremer%2003-12-2026.pdf" width="100%" height="600px">
    This browser does not support PDFs. Please download the PDF to view it: 
    <a href="https://JochenC.github.io/files/Jochen%20Cremer%2003-12-2026.pdf">Download PDF</a>.
</iframe>
