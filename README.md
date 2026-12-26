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
