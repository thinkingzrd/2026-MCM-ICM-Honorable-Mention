# 2026 美国大学生数学建模竞赛（ICM Problem D）：基于 MDP 的纽约尼克斯队财务优化决策研究

[English](README.md) | [简体中文](README-zh.md)

[![Contest](https://img.shields.io/badge/COMAP-2026%20ICM%20Problem%20D-blue)](https://www.comap.com/)
[![Award](https://img.shields.io/badge/Award-Honorable%20Mention-brightgreen)](#奖项与评委反馈)
[![Team](https://img.shields.io/badge/Team-%232623021-orange)](#)

> **2026 年美国大学生数学建模竞赛（ICM）D 题《Managing Sports for Success》** 参赛论文归档与官方评委反馈报告（队伍编号：`#2623021`）。

---

## 仓库内容

- [`2623021.pdf`](./2623021.pdf) — 最终提交论文（*MDP-Based Financial Optimization for Knicks*）。
- [`2623021Feedback.pdf`](./2623021Feedback.pdf) — COMAP 官方评委反馈报告（2026 年 5 月 7 日）。

---

## 奖项与评委反馈

- **获奖等级**：**Honorable Mention（国际二等奖 / H 奖）**（当年 D 题全球共 **1,835** 支队伍参赛）。
- **评委肯定亮点（Strengths）**：
  - **模型选择（Model Selection）**：清晰阐述了所选模型与问题场景的契合度，完整说明了输入数据筛选与针对性改进思路。
  - **模型实现（Model Implementation）**：有效落地模型并产出具有实际意义的结论，同时对结果合理性与不确定性进行了充分反思。
  - **敏感性分析（Sensitivity Analysis）**：深入检验了假设条件、输入参数与模型结构变化对结果稳健性的影响。
  - **阐释清晰度（Appropriate Explanations）**：清晰说明了“做了什么”与“为什么这样做”，将建模选择与现实商业复杂度紧密结合。
  - **创新性（Creativity）**：跳出常规解题路径，兼具想象力与严谨推理。
- **改进建议（Area for Improvement）**：
  - **摘要页（Executive Summary）**：可进一步精简聚焦问题背景、核心策略与关键结论，帮助非专业读者更快抓住研究价值。

---

## 选题背景与方法概览

本文以 NBA **纽约尼克斯队（New York Knicks）** 为实证研究对象，聚焦 **2026–2030** 五年规划周期，研究职业体育俱乐部如何在联盟工资帽与奢侈税约束、联盟扩军冲击、关键球员伤病风险以及传统电视媒体衰落的背景下，实现长期净利润与球队商业价值最大化。

### 核心建模框架
- **动态决策核心**：将球队运营建模为 **马尔可夫决策过程（MDP）**，通过递归 **Bellman 方程** 与 **滚动时域优化（Rolling Horizon Optimization, RHO）** 动态调整人员阵容与商业策略。
- **多模型耦合系统**：
  1. **球员价值评估模型**：基于非线性回归建立场上竞技指标（`WS`、`PER`、`BPM`）与商业号召力（`SP`）到投资回报率（`ROI`）的映射关系。
  2. **风险管理模型**：利用蒙特卡洛模拟刻画球员随机伤病向量与财务波动风险。
  3. **数字化转型子模型**：量化分析 **MSG+** 自营流媒体平台的商业化收益与边际贡献。

### 核心研究结论
- **策略性避税重置（Strategic Tax Reset）**：相比无节制续约的“盲目扩张”基线策略，MDP 策略能够在仿真周期内识别出合适的薪资重置窗口，避免触发复利式**重复奢侈税（Repeater Tax）**惩罚，在反事实对比中展现出更高的长期净收益优势。
- **MSG+ 数字化转型对冲**：通过刻画 **MSG+** 自营流媒体平台的商业化路径，说明了直面消费者的订阅模式如何有效对冲传统有线电视退订带来的收入下滑。
- **最优利润平台区（Optimal Profit Zone）**：敏感性与响应面分析验证了存在相对稳健的“最优利润平台区”，使竞技投入与财务杠杆达到长期均衡。

---

## 论文结构

1. **Summary Sheet** — 研究背景、MDP 框架与核心结论摘要
2. **Introduction** — 商业背景、问题剖析与整体研究流程
3. **Symbolism and Assumptions** — 核心符号定义与基本假设
4. **Data Acquisition and Preprocessing** — 16 组多源数据集（球员数据、薪资结构、财务报表与宏观经济指标）预处理
5. **Problem 1: Dynamic Decision Framework** — MDP 状态-动作空间、Bellman 最优性准则与滚动时域优化
6. **Problem 2: Player Acquisition Strategy via MDP** — 选秀、自由市场与交易渠道的 ROI 优化策略
7. **Problem 3: Strategic Adaptation under League Expansion** — 联盟扩军情境下的动态策略调整
8. **Problem 4: Strategic Decision for MSG+ Digital Transformation** — 流媒体商业模式与收入预测
9. **Problem 5: Dynamic Risk Management and Injury Response** — 核心球员伤病冲击下的应急决策响应
10. **Problem 6: Strategy Letter to the Chairman** — 致球队老板与管理层的战略备忘录
11. **Model Analysis and Robustness Assessment** — 模型优缺点、反事实分析与响应面敏感性检验
12. **Conclusion, References & Report on the Use of AI** — 结论、参考文献与 AI 使用声明
