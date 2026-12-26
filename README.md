# SET-Paper-Appendix-Data

[![Status](https://img.shields.io/badge/IEEE%20TSG-Accepted-brightgreen)](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=5165411)

Online appendix and supplementary materials for the paper accepted for publication in ***IEEE Transactions on Smart Grid***:

> **Local-Measurement-Based Safe Escape Time Prediction for Early Warning of Leakage-Induced Gas-to-Power Cascading Failures**
>
> Yuan Li, Shuai Lu\*, Wei Gu, Ruizhi Yu, Shuai Yao, Suhan Zhang, and Yijun Xu
>
> *Paper No.: TSG-01032-2026 | Received: April 22, 2026 | Revised: September 28, 2026 | Accepted: December 17, 2026*
>
> (\*Corresponding author: Shuai Lu)

---

## Abstract

Gas network leakage in integrated electricity-gas systems (IEGS) can cause progressive pressure decay at gas turbine (GT) coupling nodes and eventually trigger leakage-induced gas-to-power cascading failures. Existing warning methods typically require full gas network information or repeated high-fidelity dynamic simulations, limiting their applicability in system dispatch. To address this, we propose a local-measurement-based safe escape time (SET) prediction framework for early warning of such cascading failures. First, a local single-port equivalent dynamic representation is derived to characterize pressure evolution at the GT coupling node, with the effects of unobservable global gas network states and boundary conditions absorbed into a time-varying equivalent parameter set. Second, a physics-informed online prediction framework is developed by combining a closed-form analytical predictor with recursive parameter tracking, enabling continuous model updates using only local pressure and flow measurements. Third, an uncertainty-aware SET prediction mechanism is proposed through adaptive prediction-horizon selection and conservative warning assessment. Case studies demonstrate that the proposed framework provides accurate, computationally efficient SET-based warnings under limited observability.

---

## Overview of Supplementary Materials

This repository serves as **Ref. [26]** in the accepted manuscript and provides the detailed mathematical derivations omitted from the main text due to page limits in [`Supplementary_Materials.pdf`](./Supplementary_Materials.pdf):

- **Appendix A — Explicit Expressions of $\mathbf{J}_k(s)$ and $\mathbf{R}_k(s)$**
  Rigorous derivation of the single-pipeline transfer matrix $\mathbf{J}_k(s)$ and the zero-input response vector $\mathbf{R}_k(s)$ in the Laplace domain, establishing the pipeline-level transmission form in **Eq. (8)** of the main text.

- **Appendix B — Construction of the Complete Network Equation**
  Step-by-step assembly of the network-wide coupled equation in **Eq. (11)** from individual pipeline port equations, selector matrices, sparse incidence-type matrices, pressure continuity, nodal flow conservation, and boundary conditions.

- **Appendix C — Proof of Invertibility**
  Proof of the invertibility of $\mathbf{A}(s)$ in the Laplace half-plane $\mathrm{Re}(s) \ge 0$ (including invertibility of the internal elimination block and the grounded nodal operator), justifying the Schur-complement reduction from **Eq. (11)** to **Eq. (12)–(13)** in the main text.
