# 2026 ICM Problem D: MDP-Based Financial Optimization for the New York Knicks

[English](README.md) | [简体中文](README-zh.md)

[![Contest](https://img.shields.io/badge/COMAP-2026%20ICM%20Problem%20D-blue)](https://www.comap.com/)
[![Award](https://img.shields.io/badge/Award-Honorable%20Mention-brightgreen)](#award--judges-feedback)
[![Team](https://img.shields.io/badge/Team-%232623021-orange)](#)

> Solution archive and official judges' feedback report for the **2026 Interdisciplinary Contest in Modeling (ICM) Problem D: Managing Sports for Success** (Team `#2623021`).

---

## Repository Contents

- [`2623021.pdf`](./2623021.pdf) — Final submitted solution paper (*MDP-Based Financial Optimization for Knicks*).
- [`2623021Feedback.pdf`](./2623021Feedback.pdf) — Official COMAP Judges' Feedback Report (May 07, 2026).

---

## Award & Judges' Feedback

- **Result**: **Honorable Mention** (among **1,835** international teams competing in Problem D).
- **Judges' Highlighted Strengths**:
  - **Model Selection**: Clear explanation of why the chosen modeling methods fit the problem, including input/data selection and problem-specific adaptations.
  - **Model Implementation**: Effective model execution producing meaningful results, paired with thoughtful reflection and discussion of uncertainty.
  - **Sensitivity Analysis**: Thorough examination of how changes in assumptions, inputs, and model structure affect results.
  - **Appropriate Explanations**: Clear explanations of both what was done and why, connecting modeling choices directly to real-world complexity.
  - **Creativity**: Strong creativity beyond the expected path, combining imaginative thinking with careful reasoning.
- **Area for Improvement**:
  - **Executive Summary**: Further sharpen conciseness and focus when highlighting the problem, strategy, and key findings so non-experts can quickly grasp the work's importance.

---

## Problem & Methodology Overview

Using the **New York Knicks (NBA)** as the empirical case over the **2026–2030** horizon, this paper investigates how a professional sports franchise can maximize long-term net profit and enterprise value while balancing roster competitiveness under NBA salary cap regulations, league expansion, injury risks, and structural shifts in sports media.

### Core Framework
- **Dynamic Decision Core**: Formulates franchise management as a **Markov Decision Process (MDP)** solved via the recursive **Bellman Equation** and **Rolling Horizon Optimization (RHO)** to dynamically recalibrate roster and business decisions across changing state vectors.
- **Multi-Model Coupling System**:
  1. **Player Value Assessment Model** — Non-linear regression linking athletic performance metrics (`WS`, `PER`, `BPM`) and commercial appeal (`SP`) to return on investment (`ROI`).
  2. **Risk Management Model** — Monte Carlo simulations modeling stochastic player injury vectors and financial volatility.
  3. **Digital Transformation Sub-model** — Evaluates direct-to-consumer streaming economics via the **MSG+** platform.

### Key Takeaways
- **Strategic Tax Reset**: Rather than continuously escalating payroll, the MDP policy identifies an optimal timing window to reset luxury tax exposure and prevent compounding **Repeater Tax** penalties, outperforming a naive "retain-all-stars" expansion baseline in counterfactual tests.
- **Digital Media Pivot**: Modeling the **MSG+** direct-to-consumer platform illustrates how streaming monetization can help hedge against long-term linear cable (cord-cutting) revenue decline.
- **Optimal Profit Zone**: Sensitivity and response-surface analyses reveal a robust "Optimal Profit Plateau" where competitive investment and financial leverage reach equilibrium.

---

## Paper Structure

1. **Summary Sheet** — High-level overview of the MDP framework and headline outcomes
2. **Introduction** — Background, problem analysis, and workflow overview
3. **Symbolism and Assumptions** — Key notations and modeling assumptions
4. **Data Acquisition and Preprocessing** — Integration of 16 multi-source datasets (NBA stats, salaries, financials, and macro indicators)
5. **Problem 1: Dynamic Decision Framework** — MDP state-action space, Bellman optimality, and RHO
6. **Problem 2: Player Acquisition Strategy via MDP** — Draft, free agency, and trade ROI optimization
7. **Problem 3: Strategic Adaptation under League Expansion** — Strategic adjustments to new franchise entry
8. **Problem 4: Strategic Decision for MSG+ Digital Transformation** — Streaming monetization and margin analysis
9. **Problem 5: Dynamic Risk Management and Injury Response** — Contingency strategy for key-player injuries
10. **Problem 6: Strategy Letter to the Chairman** — Executive memorandum summarizing recommendations and risk trade-offs
11. **Model Analysis and Robustness Assessment** — Strengths, limitations, counterfactual comparison, and sensitivity analysis
12. **Conclusion, References & Report on the Use of AI**
