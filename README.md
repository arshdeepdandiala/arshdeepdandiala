# Arshdeep Singh

**Operations Research / Supply Chain Optimization.** 8+ years inside ERP systems, now building the models behind them.

I'm a Business Analyst in Ottawa working on ERP, supply chain, procurement and inventory control. I hold an MEng in Industrial Engineering (Operations Research) from Concordia, plus ASCM CPIM and ISCEA Certified Forecaster and Demand Planner credentials. This profile collects optimization and simulation projects built on public or synthetic data, each compared against a current-practice baseline.

## Projects

| Project | Business question | Technique | Result |
| --- | --- | --- | --- |
| [supplier-allocation-milp](https://github.com/arshdeepdandiala/supplier-allocation-milp) | Which supplier contracts should a DC sign when demand is uncertain and suppliers sometimes fail to deliver? | Two-stage stochastic MILP with CVaR (Pyomo, HiGHS, sample average approximation) | 8% more profit than a rule-following buyer ($8.0K a quarter) at 92.7% fill on Walmart M5 demand; CVaR protects bad quarters where a dual-sourcing cap makes them worse |
| [demand-forecast-replenishment](https://github.com/arshdeepdandiala/demand-forecast-replenishment) | Which forecast should drive replenishment when sales data hides its own stock-outs? | Forecasting engine: stock-out censoring, exponential smoothing from scratch, LightGBM, quantile forecasts + simulation | Halves inventory cost vs a weeks-of-supply rule ($31.4K → $16.2K) at a 99.3% fill rate, on a held-out year of Walmart M5 data |
| [inventory-optimization](https://github.com/arshdeepdandiala/inventory-optimization) | How much stock should a DC and its stores hold to hit a fill target, and where should it sit? | Inventory library: quantile-fitted demand, (R, S) policies, guaranteed-service MEIO, simulation-optimisation | 38% less inventory and 19% lower holding cost than a days-of-cover rule at 94.7% fill; tuned policies land within ~1 pt of 90/95/98% targets on a held-out year of Walmart M5 data |
| [capacitated-lot-sizing](https://github.com/arshdeepdandiala/capacitated-lot-sizing) | What should a bottleneck line make each week, and how much, when the plan is redone every week? | Capacitated lot-sizing MILP (Pyomo, HiGHS) + rolling-horizon simulation | 13% lower cost than an ERP planner's lot-sizing rule at the same 100% on-time delivery, with 35% fewer near-term schedule changes |

_More projects coming: vehicle routing (C++), Canadian network design._

## Skills

Python (pandas, NumPy) · Pyomo / PuLP · Google OR-Tools (routing, CP-SAT) · HiGHS / CBC · SimPy · Monte Carlo simulation · statsforecast · LightGBM · SQL · Power BI · pytest · GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/arshdeepdandial/) · arshdeepdandiala@gmail.com
