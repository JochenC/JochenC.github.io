---
title: "Transferable Graph Learning for Transmission Congestion Management via Busbar Splitting"
collection: talks
type: "Invited Talk"
permalink: /talks/2026-10-29-gridfm-porto-transferable-graph-learning
venue: "GridFM Workshop"
date: 2026-10-29
location: "Porto, Portugal"
---

At the GridFM Workshop in Porto, I presented joint research with Ali Rajaei (lead author) and Peter Palensky from the [Delft AI Energy Lab](https://www.tudelft.nl/ai/delft-ai-energy-lab) on transferable graph learning for transmission congestion management. The talk explored how machine learning and mathematical optimisation can complement each other in identifying congestion-relieving network reconfigurations.

Our approach combines graph neural networks (GNNs) with mixed-integer programming, using the structure of the power grid to inform candidate selection while retaining optimisation for the final decisions. Case studies on IEEE and GOC benchmark systems examined computational efficiency, generalisation under topology changes, and transfer learning across different networks.

A central message was that **topology-aware learning can accelerate optimisation, but transferability cannot be taken for granted**. The results highlighted the remaining challenges of zero-shot generalisation to unseen grids, combining multiple actions, and obtaining labelled training data. These questions are particularly relevant to the broader development of foundation models for power system operations.

Slides:  
<iframe src="https://JochenC.github.io/files/Jochen%20Cremer%20opt%2029-10-2026.pdf" width="100%" height="600px">
    This browser does not support PDFs. Please download the PDF to view it: 
    <a href="https://JochenC.github.io/files/Jochen%20Cremer%20opt%2029-10-2026.pdf">Download PDF</a>.
</iframe>
