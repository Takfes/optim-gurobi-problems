# optim-gurobi-problems

Modeling exercises based on Gurobi's official [Jupyter Notebook Examples](https://www.gurobi.com/jupyter_models/) gallery ([GitHub](https://github.com/Gurobi/modeling-examples)), solved with Pyomo + GLPK rather than gurobipy.

## Contents

| Folder | Problem | Status | Framework |
|---|---|---|---|
| `factory-planning` | Multi-period production planning under machine and storage constraints | Complete | Pyomo/GLPK |
| `food-manufacture` | Blending vegetable and non-vegetable oils to meet nutritional constraints | Complete | Pyomo/GLPK |
| `portfolio-investment` | Allocating capital across investments to balance return and risk | Complete | Pyomo/GLPK |
| `refinery-optimisation` | Crude oil blending and refining to maximize profit | Complete | Pyomo/GLPK |
| `tariff-rates` | Power generation tariff scheduling against time-varying demand | Complete | Pyomo/GLPK |
| `driver-assignment` | Assigning drivers to delivery routes to minimize cost | Pending | Pyomo/GLPK |
| `tech-routing-scheduling` | Scheduling technicians across depots and routes with time constraints | Pending | Pyomo/GLPK |
| `vehicle-rental` | Balancing a rental vehicle fleet across depots to meet demand | Pending | Pyomo/GLPK |

Requires `pandas`, `pyomo`, and a GLPK installation (e.g. `brew install glpk`) on `PATH`.
