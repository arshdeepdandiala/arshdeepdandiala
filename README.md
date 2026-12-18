# Arshdeep Singh

**Operations Research / Supply Chain Optimization.** 8+ years inside ERP systems, now building the models behind them.

I'm a business analyst in Ottawa working on ERP, supply chain, procurement and inventory control. I hold an MEng in Industrial Engineering (Operations Research) from Concordia and the ISCEA Certified Forecaster and Demand Planner credential, and I'm ASCM CPIM trained. This profile collects optimization and simulation projects built on public or synthetic data, each compared against a current-practice baseline.

## Projects

| Project | Business question | Technique | Result |
| --- | --- | --- | --- |
| [supplier-allocation-milp](https://github.com/arshdeepdandiala/supplier-allocation-milp) | Which supplier contracts should a DC sign when demand is uncertain and suppliers sometimes fail to deliver? | Two-stage stochastic MILP with CVaR (Pyomo, HiGHS, sample average approximation) | 8% more profit than a rule-following buyer ($8.0K a quarter) at 92.7% fill on Walmart M5 demand; CVaR protects bad quarters where a dual-sourcing cap makes them worse |
| [demand-forecast-replenishment](https://github.com/arshdeepdandiala/demand-forecast-replenishment) | Which forecast should drive replenishment when sales data hides its own stock-outs? | Forecasting engine: stock-out censoring, exponential smoothing from scratch, LightGBM, quantile forecasts + simulation | Halves total cost (holding plus lost sales) vs a weeks-of-supply rule ($31.4K → $16.2K) at a 99.3% fill rate, on a held-out year of Walmart M5 data |
| [inventory-optimization](https://github.com/arshdeepdandiala/inventory-optimization) | How much stock should a DC and its stores hold to hit a fill target, and where should it sit? | Inventory library: quantile-fitted demand, (R, S) policies, guaranteed-service MEIO, simulation-optimisation | 38% less inventory and 19% lower holding cost than a days-of-cover rule at 94.7% fill; tuned policies land within ~1 pt of 90/95/98% targets on a held-out year of Walmart M5 data |
| [capacitated-lot-sizing](https://github.com/arshdeepdandiala/capacitated-lot-sizing) | What should every mixing tank and packing line make each week, when the plan is redone every week on real demand? | Multi-level lot-sizing MIP (Pyomo, HiGHS), facility-location reformulation, relax-and-fix + fix-and-optimize, 51-week rolling run | 29% lower cost than MRP with capacity repair (about $216K a year), 99.9% on time vs 98.1% |
| [supply-chain-decision-app](https://github.com/arshdeepdandiala/supply-chain-decision-app) | What should a planner approve this week, from forecast to production plan, and what changes if an assumption changes? | Streamlit decision app chaining the four repos through validated data contracts; live re-solve (two-stage MILP, multi-level MIP) and what-if scenarios ([live app](https://supply-chain-decision-app-imjx6uvyz7mwkwbltap2mj.streamlit.app)) | Runs the whole cycle in ~25 s, each step against today's rule; e.g. losing the largest supplier cuts the sourcing edge from $7.8K to $5.5K a quarter |
| [vehicle-routing-alns](https://github.com/arshdeepdandiala/vehicle-routing-alns) | How many trucks and kilometres does a good search save when every store has a delivery window? | C++20 adaptive large neighbourhood search with O(1) time-window move checks, vs Google OR-Tools on all 56 Solomon instances | 409.8 trucks vs 405 best-known and 436 for OR-Tools at 30 s; 0.82 fewer trucks a day than a strong construction heuristic (~$83K a year) |
| [canada-network-design](https://github.com/arshdeepdandiala/canada-network-design) | Which distribution centres should a national distributor run when demand five years out is uncertain by region? | Two-stage stochastic facility location; Benders decomposition in C++20 (HiGHS C++ API, std::jthread) vs the full MILP | Re-planning saves $15.8M a year (9.4%) out of sample vs keeping today's 8 DCs; Benders is 66× faster than the full MILP at 50 scenarios and solves 1,000 |

More about my ERP and planning work: [arshdeepsingh.ca](https://arshdeepsingh.ca)

## Skills

Python (pandas, NumPy) · C++20 (CMake, GoogleTest, Google Benchmark, sanitizers) · Pyomo / PuLP · Google OR-Tools (routing, CP-SAT) · HiGHS / CBC · Benders decomposition · metaheuristics (ALNS) · SimPy · Monte Carlo simulation · statsforecast · LightGBM · Streamlit · SQL · Power BI · pytest · GitHub Actions
