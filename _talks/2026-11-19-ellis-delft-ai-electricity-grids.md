---
title: "AI for Electricity Grids: When Specialization Meets Generalization"
collection: talks
type: "Invited Talk"
permalink: /talks/2026-11-19-ellis-delft-ai-electricity-grids
venue: "ELLIS Unit Delft"
date: 2026-11-19
location: "Delft, Netherlands"
---

At ELLIS Unit Delft, I presented research from the [TU Delft AI Energy Lab](https://www.tudelft.nl/ai/delft-ai-energy-lab) on how machine learning can support electricity grids while respecting the physical structure of the domain. The talk explored the tension between **task specialization and generalization**: specialized models exploit domain knowledge and can learn from limited data, whereas foundation models aim to transfer knowledge across a wider range of tasks.

Using dynamic security assessment and distribution system state estimation as examples, I discussed supervised surrogate models, weakly supervised learning and deep statistical solvers. Incorporating power flow equations, network topology and noisy measurements into learning methods provides a way to exploit physical knowledge rather than relying solely on labelled data. A key challenge remains reliable performance on unseen operating conditions, topologies and other out-of-distribution scenarios.

I then explored self-supervised learning and the need for large-scale synthetic grid data for pre-training. Building on the AI-EFFECT project and our open-source [Power Grid Data Synthesizer](https://github.com/TU-Delft-AI-Energy-Lab/power-grid-synthesizer), I presented approaches to generating realistic network structures and operating conditions. The talk concluded by contrasting hybrid, task-specific approaches with broadly trained foundation models and highlighting the importance of domain-aware architectures for generalization.

Slides:
<iframe src="https://JochenC.github.io/files/Jochen%20Cremer%2019-11.pdf" width="100%" height="600px">
    This browser does not support PDFs. Please download the PDF to view it: 
    <a href="https://JochenC.github.io/files/Jochen%20Cremer%2019-11.pdf">Download PDF</a>.
</iframe>
