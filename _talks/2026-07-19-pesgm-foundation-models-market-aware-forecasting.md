---
title: "Learning the Grid: From Foundation Models to Market-Aware Forecasting"
collection: talks
type: "Panel"
permalink: /talks/2026-07-19-pesgm-foundation-models-market-aware-forecasting
venue: "IEEE PES General Meeting 2026 — Artificial Intelligence for Power System Planning and Operation"
date: 2026-07-19
location: "Montreal, Canada"
---

<!-- Date is the conference opening day used for sorting; exact panel date to be confirmed. -->

At the IEEE PES General Meeting 2026 in Montreal, I presented research from the [Delft AI Energy Lab](https://www.tudelft.nl/ai/delft-ai-energy-lab), led by Runyao Yu, on the role of foundation models and market-aware learning in electricity price forecasting. The talk examined how improved predictability can support flexibility and decision-making in increasingly electrified energy systems.

For day-ahead markets, I introduced [PriceFM](https://arxiv.org/abs/2508.04875), a foundation model for probabilistic electricity price forecasting that learns from data across 38 European regions. The approach incorporates regional heterogeneity and grid topology, illustrating how domain knowledge can improve generalisation and probabilistic calibration.

For continuous intraday markets, I discussed [OrderFusion](https://arxiv.org/abs/2502.06830), which explicitly models interactions between buy and sell orders. Unlike regular day-ahead time series, intraday markets exhibit irregular trading activity and strategic interactions, motivating architectures that account for market microstructure.

The talk concluded that **generalisation must be designed around the characteristics of each market**. Future research directions include curating specialised training data and combining market forecasting models with physical grid models.

Slides:  
<iframe src="https://JochenC.github.io/files/Jochen%20Cremer%20-%20Learning%20the%20Grid%20From%20Foundation%20Models%20to%20Market-Aware%20Forecasting%20-%20short.pdf" width="100%" height="600px">
    This browser does not support PDFs. Please download the PDF to view it: 
    <a href="https://JochenC.github.io/files/Jochen%20Cremer%20-%20Learning%20the%20Grid%20From%20Foundation%20Models%20to%20Market-Aware%20Forecasting%20-%20short.pdf">Download PDF</a>.
</iframe>
