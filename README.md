<div align="center">
  <img src="banner-2026-12.png" width="100%" alt="Vrushabh Jain, Mumbai. AI Engineer and Quant Developer. injection-resistant-agent: attack success 22% to 9%. lean-audit: audits AI-written Lean proofs, no LLM. orderbook-engine: C++17 price-time matching, about 3.5M orders per second. CGPO-Project: GNN and A2C portfolio agent, trained on GPU." />
</div>

<p align="center">
  <a href="https://linkedin.com/in/vru-jain">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="https://stackoverflow.com/users/22717445">
    <img src="https://img.shields.io/badge/Stack%20Overflow-FE7A16?style=flat-square&logo=stack-overflow&logoColor=white" alt="Stack Overflow" />
  </a>
  &nbsp;
  <a href="mailto:vrushabhjain2016@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

## About

I'm an AI engineer and quant developer in Mumbai, working as an AI/ML Engineer at Martech Systems.

On the AI side, I build systems a person can check. [injection-resistant-agent](https://github.com/Vru-Jain/injection-resistant-agent) trains a small tool-using model to ignore instructions hidden in the emails and files it reads, and [lean-audit](https://github.com/Vru-Jain/lean-audit) tells mathematicians what an AI-written Lean proof actually proves and what is left to read. At work I build document pipelines where a deterministic engine does the work and a self-hosted LLM handles only what the rules can't. [Parsel](https://github.com/Vru-Jain/parsel) is the public example: it turns spare-parts tables in ship manuals into structured Excel, and calls a local Ollama model only for layouts it has never seen.

On the quant side, I build the infrastructure under trading: a C++17 matching engine, an options pricing library, an event-driven backtester, and a live order book feed. The two meet in **CGPO**, where a graph neural network and a reinforcement-learning agent decide portfolio weights.

Each repo backs its main claim with a test. The backtester proves it can't see the next bar, and the pricing library computes its Greeks three independent ways and checks that they agree.

---

## AI Safety & Verification

| Project | What it shows |
|---|---|
| [injection-resistant-agent](https://github.com/Vru-Jain/injection-resistant-agent) | Trains a 3.35B tool-using model to ignore instructions planted in tool results: attack success 22% to 9%, and 25% to 8% on attack types held out of training. The README reports what failed too. Lexsi Labs AI Safety and Alignment Hackathon, Nov 2026 |
| [lean-audit](https://github.com/Vru-Jain/lean-audit) | Audits compiled Lean 4 proofs against their paper and writes one report for the mathematicians who must check it. Built for Anthropic's AI-written VP ≠ VNP formalization. No language model |

## Open Source

Merged into [REANA](https://github.com/reanahub), CERN's reproducible analysis platform:

| Pull request | What it does |
|---|---|
| [reana-server#819](https://github.com/reanahub/reana-server/pull/819) | Caps the size of workflow-creation requests |
| [reana-client#794](https://github.com/reanahub/reana-client/pull/794) | Refreshes the access token when its saved expiry is invalid |
| [reana-commons#601](https://github.com/reanahub/reana-commons/pull/601) | Keeps the API spec in step with the server |

---

## Featured Research

### Cognitive Graph Portfolio Optimization (CGPO)

An adaptive portfolio allocation framework that integrates graph theory with cognitive computing. The project models asset relationships as dynamic networks to optimize risk-adjusted returns in non-stationary markets.

**Technical Core**
- **Graph Engine** — network-based asset dependency modeling.
- **Market Environment** — custom simulation logic for regime-switching scenarios.
- **Optimization** — algorithms for strategic portfolio rebalancing and risk mitigation.

[![Research Paper](https://img.shields.io/badge/Read%20the%20Paper-PDF-informational?style=flat-square&logo=google-scholar&logoColor=white)](https://github.com/Vru-Jain/CGPO-Project/blob/d201c2793526b28b998d55f6cc63fc829a640ca0/LogBook/CGPO_Research_Paper.pdf)

---

## Systems & Infrastructure

Beyond CGPO, these prove out the engineering side of quant work — a matching engine, a pricing library, and the infrastructure to test and feed strategies. Each is verifiably correct: real test suites, cross-checked against known values, and honest about what didn't work.

| Project | What it proves |
|---|---|
| [orderbook-engine](https://github.com/Vru-Jain/orderbook-engine) | C++17 limit order book, price-time priority matching, O(1) cancellation, ~3.5M orders/sec |
| [options-pricing-lib](https://github.com/Vru-Jain/options-pricing-lib) | Black-Scholes, binomial tree, Monte Carlo & implied vol — cross-validated three independent ways |
| [backtest-engine](https://github.com/Vru-Jain/backtest-engine) | Event-driven backtester with a structurally provable no-look-ahead guarantee |
| [stat-arb-research](https://github.com/Vru-Jain/stat-arb-research) | Cointegration + GARCH + pairs signal research, reported honestly — including a negative out-of-sample result |
| [market-feed-handler](https://github.com/Vru-Jain/market-feed-handler) | Real-time Binance order book reconstruction with latency instrumentation |

---

## Market Pulse

> Tracks four indices relevant to my research universe. Auto-updated every 6 hours on trading days via GitHub Actions.

<!-- START MARKET_DATA -->
| Index | Price | Change |
|---|---:|---:|
| S&P 500 | 7,430.93 | &#9650; +0.71% |
| NASDAQ | 25,187.15 | &#9650; +0.63% |
| Nifty 50 | 25,280.40 | &#9660; -0.96% |
| Gold | 3,646.70 | &#9650; +0.78% |

<sub>Last updated: 2026-12-25 04:22 UTC</sub>
<!-- END MARKET_DATA -->

---

## Technical Skills

**Quantitative & Mathematical**
- Portfolio optimization: mean-variance, Black-Litterman, factor models, shrinkage estimation
- Stochastic calculus, Black-Scholes framework, Monte Carlo simulation
- Statistical inference, time-series analysis, regime-switching models
- Risk metrics: VaR, CVaR, Sharpe ratio, Sortino ratio, maximum drawdown

**Programming & Scripting**
<p>
  <img src="https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/C%2B%2B-%2300599C.svg?style=flat-square&logo=c%2B%2B&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/SQL-4479A1.svg?style=flat-square&logo=mysql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/PowerShell-%235391FE.svg?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell" />
</p>

**Data Science & Machine Learning**
<p>
  <img src="https://img.shields.io/badge/Pandas-%23150458.svg?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-%23013243.svg?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=flat-square&logo=Matplotlib&logoColor=black" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat-square&logo=PyTorch&logoColor=white" alt="PyTorch" />
</p>

**Infrastructure & DevOps**
<p>
  <img src="https://img.shields.io/badge/Docker-%230db7ed.svg?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Vercel-%23000000.svg?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Modal-%2300C2FF.svg?style=flat-square&logoColor=white" alt="Modal" />
  <img src="https://img.shields.io/badge/Git-%23F05033.svg?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

---

## Contribution Graph

<div align="center">
  <img src="https://raw.githubusercontent.com/Vru-Jain/Vru-Jain/output/github-contribution-grid-snake.svg" alt="Contribution Graph" />
</div>

---

<p align="center">
  <sub>Open to AI engineering, AI safety and quantitative developer roles, and to open-source collaboration.</sub>
</p>
