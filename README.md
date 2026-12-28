# Daniel Jeun

**Machine learning research and the engineering behind it.** I study where ML systems fail, why, and which fixes still hold once you count their cost.

M.S. student in Artificial Intelligence at NJIT (expected May 2027) and student researcher at the AIM Lab, NJIT. Previously at the Qatar Computing Research Institute.

[Website](https://danijeun.com) · [Resume](https://danijeun.com/Daniel_Jeun_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/danijeun) · [Email](mailto:danijeun@gmail.com)

> Looking for **research engineer and research scientist roles** in AI/ML, summer and full time.

## Research interests

- **Retrieval and vector search:** what average recall hides, and what happens when real queries don't look like the indexed data.
- **Evaluation under shift:** testing on data the model has never seen, with leakage checks, simple baselines and intervals.
- **Learning with expensive simulators:** surrogate models and reinforcement learning when each real evaluation takes hours.
- **Language models:** tool use without native function calling, and models that say when they aren't sure.
- **AI safety (current reading):** misalignment, reward misspecification, and whether AI systems can reliably check each other's work.

## Selected research

### [When nearest neighbor search fails in high dimensions](https://github.com/danijeun/vector-search-failure-modes)

*With Akhilesh Kocherla, 2026. [Report](https://github.com/danijeun/vector-search-failure-modes/blob/main/reports/final_report.pdf) · [Code](https://github.com/danijeun/vector-search-failure-modes)*

Exact search, LSH and HNSW across 118 controlled settings, on synthetic data and on Cohere and OpenAI embeddings.

- Intrinsic dimension predicts failure. The number of columns does not.
- Real user questions need about twice the HNSW search effort of held out passages, and the gap grows with the collection.
- Starting the search at the true nearest neighbor adds only about 0.01 recall on real data. The likelier problem is that the true neighbors of hard queries are barely linked to each other.
- **Negative result:** our graph fixes raised recall from 0.902 to as much as 0.949 at the same search setting, then lost the gain at equal speed.

<a href="https://github.com/danijeun/vector-search-failure-modes"><img src="https://raw.githubusercontent.com/danijeun/vector-search-failure-modes/main/results/week4/fig_paths.png" alt="Three charts. A better starting point barely changes HNSW recall, recall rises with the number of links among the true neighbors, and reducing hubness leaves recall unchanged." width="820"></a>

### [Calibrating a weather model with surrogate assisted RL](https://github.com/danijeun/Surrogate-Assisted-Soft-Actor-Critic-for-Steering-WRF-Solar-Microphysics-Parameters)

*With Husain Attarwala, Paridhi Bhardwaj and Irfan Rathore, advised by Prof. Chase Wu, 2026. [Code](https://github.com/danijeun/Surrogate-Assisted-Soft-Actor-Critic-for-Steering-WRF-Solar-Microphysics-Parameters)*

Soft Actor-Critic trained against a probabilistic neural surrogate of WRF-Solar, with one real simulation of about three hours per loop, run on an HPC cluster with SLURM.

- Best RMSE of 65.05 W/m² against ARM observations, compared with 65.21 for the best of 20 Latin Hypercube samples. The margin is small.
- The more useful output is the map of the response surface, including a sharp cliff at low droplet dispersion, and a record of what went wrong in the training runs.

### [Football without xG](https://github.com/danijeun/football_without_xg)

*With Nidhi Sakpal and Bhavyaa Saxena, 2026. [Report](https://github.com/danijeun/football_without_xg/blob/main/reports/milestone4/Milestone4_Report.pdf) · [Code](https://github.com/danijeun/football_without_xg)*

A public dataset lost 165 of its 267 columns mid season. We measured how much of the lost signal can be rebuilt, always testing on a season the model never saw. I built the expected goals models and the data harmonization.

- Recovered expected goals with R² 0.867, against 0.701 for a shot count baseline.
- Player position does not come back: macro F1 0.701, against 0.911 with every column.

## Research engineering

| Project | What it is |
|---|---|
| [Fanar MCP](https://github.com/danijeun/fanar-mcp-app) | Tool calling through prompting for an Arabic language model that has no native support, from my QCRI internship and a hackathon. The [server](https://github.com/danijeun/fanar-mcp-server) is [on npm](https://www.npmjs.com/package/@danijeun/fanar-mcp-server). |
| [Heirloom](https://github.com/danijeun/heirloom) | Claude transcribes handwritten family documents and flags the words it isn't sure of, so an elder can correct them. Hackathon team project. |
| [Foresee](https://github.com/danijeun/foresee-app) | AutoML web app that goes from a CSV to trained models and a PDF report. Team project. |
| [Credit default pipeline](https://github.com/danijeun/credit-card-default-classification) | Credit risk models in R, reported by seven agents where none checks its own output. |
| [WRF visualization](https://github.com/danijeun/wrf-visualization-app) | Streamlit and xarray app for comparing weather simulations with observations. |

## Tools

**ML and data:** Python, PyTorch, scikit-learn, FAISS, hnswlib, XGBoost, NumPy, pandas, R<br>
**Systems:** SLURM, Docker, Linux, FastAPI, PostgreSQL, GitHub Actions<br>
**Also:** TypeScript, React, Model Context Protocol

---

Off the laptop I fence épée and captain NJIT's NCAA Division I team.
