<h1 align="center">Anirudh Katupilla</h1>
<p align="center">RL post-training against rewards you can only measure, not differentiate.</p>

<p align="center">
  <img src="assets/betta.gif" alt="A pixel-art betta fish swimming in a square tank with plants" width="320">
</p>

<p align="center">
  <a href="https://anirudh-ka.github.io"><img src="https://img.shields.io/badge/portfolio-anirudh--ka.github.io-d4ff00?style=flat-square&labelColor=0b0b0d" alt="portfolio"></a>
  <a href="https://arxiv.org/abs/2607.09886"><img src="https://img.shields.io/badge/arXiv-2607.09886-d4ff00?style=flat-square&labelColor=0b0b0d" alt="arXiv"></a>
  <a href="https://linkedin.com/in/anirudh-katupilla"><img src="https://img.shields.io/badge/linkedin-anirudh--katupilla-d4ff00?style=flat-square&labelColor=0b0b0d" alt="LinkedIn"></a>
  <a href="mailto:anirudhkoff@gmail.com"><img src="https://img.shields.io/badge/email-anirudhkoff%40gmail.com-d4ff00?style=flat-square&labelColor=0b0b0d" alt="email"></a>
</p>

### About

I post-train small models with reinforcement learning against rewards that come out of a tool, not a gradient: a hidden test suite the policy never sees, an LLM judge scoring honesty under a regression penalty, a fixed training budget. Most of the work is on the reward and the controls around it: keeping it out of the policy's reach, cheap to evaluate, faithful to the task, and compared against the simplest baseline at equal budget.

M.S. in Applied Machine Learning at the University of Maryland (May 2027). Teaching assistant for the graduate reinforcement learning course. Co-author of a nonparametric Bayesian inverse RL preprint on arXiv. Kaggle silver medalist.

### Numbers

| Figure | Where it comes from |
|:--|:--|
| **29.1% → 71.2%** | held-out solve rate after post-training Qwen2.5-0.5B on an execution-verified reward |
| **ARI 1.000** | reward clusters recovered by Bayesian inverse RL, against 0.000 for MaxEnt IRL |
| **4.79×** | speedup of the data-parallel Gibbs sampler at 8 workers on a SLURM cluster |
| **Top 3%** | Kaggle silver, RSNA knee MRI: 182nd of about 6,300 teams, 28th on efficiency |

### Projects

| Project | What it is | Stack |
|:--|:--|:--|
| [**code-repair-rl**](https://github.com/Anirudh-Ka/code-repair-rl) | Post-training a small LLM for program repair against unit tests the policy never sees. SFT, GRPO, DPO and GRPO with a learned inverse-RL reward, 416 held-out tasks, 3 seeds. | `GRPO` `DPO` `SFT` `TRL` `Modal` |
| [**np_bayes_irl**](https://github.com/Anirudh-Ka/np_bayes_irl) | Nonparametric Bayesian inverse RL with a Dirichlet Process prior and a data-parallel collapsed Gibbs sampler on Ray. [arXiv:2607.09886](https://arxiv.org/abs/2607.09886). | `Inverse RL` `MCMC` `Ray` `SLURM` |
| **Truth Serum** | The Steerability Challenge, NeurIPS 2026 workshop: honesty steering for Qwen3, Gemma 4 and Granite 4 under a 3× regression penalty. Local eval harness, verified scoring rule, leaderboard replay. Results pending. | `vLLM` `LLM-as-judge` |
| [**SAGE**](https://github.com/Anirudh-Ka/SAGE) | Five-agent LangGraph system with Redis pub/sub coordination, AutoARIMA/MSTL demand forecasting and LLM invoice parsing. | `LangGraph` `Claude API` `Redis` |
| [**PINN-Pipe-Network-Pressure**](https://github.com/Anirudh-Ka/PINN-Pipe-Network-Pressure) | Physics-informed network for pressure across pipe networks, Navier–Stokes and Darcy–Weisbach in the loss. | `PINN` `PyTorch` |
| [**Grid-Navigation-using-MaxEnt-IRL**](https://github.com/Anirudh-Ka/Grid-Navigation-using-MaxEnt-IRL) | Maximum-entropy inverse RL that learns obstacle navigation from expert demonstrations. | `MaxEnt IRL` `Planning` |
| [**wholesale-po-pipeline**](https://github.com/Anirudh-Ka/wholesale-po-pipeline) | FastAPI purchase-order validation with Claude API document parsing and n8n orchestration, 17-test pytest suite. | `FastAPI` `n8n` |

### Stack

`GRPO` `PPO` `DPO` `SFT` `LoRA` `inverse RL` `reward design` `equal-budget baselines` `PyTorch` `TRL` `vLLM` `MCMC` `Ray` `SLURM` `Docker` `Modal` `LangGraph` `Python` `SQL`

### Contact

Open to research collaborations, internships and post-training roles. Fastest route is email; the portfolio has the long version of everything above.

