# 🚚 Supply Chain Network Optimization with PuLP

A linear/integer programming project that models a two-stage supply chain and finds the **minimum-cost transportation plan** from factories to distribution centers and then to markets.

> 📓 [Open the complete notebook](notebooks/supply_chain_network_optimization.ipynb)

## 🎯 Optimization Problem

The network contains:

- **2 factories:** Factory A and Factory B
- **3 distribution centers:** DC A, DC B and DC C
- **3 markets:** Market A, Market B and Market C
- **15 integer decision variables** representing quantities shipped on each possible lane

The objective is to satisfy market demand while respecting factory and distribution-center capacities at the **lowest possible transportation cost**.

## 🗺️ Supply Chain Network

![Supply Chain Network](images/network_structure.png)

Both factories can supply all three distribution centers, and each distribution center can deliver to all three markets.

## 🏭 Factory Capacity

![Factory Capacity](images/factory_capacity.png)

| Factory | Monthly Capacity |
|---|---:|
| Factory A | 5,000 |
| Factory B | 3,000 |
| **Total** | **8,000** |

## 🏢 Distribution Center Capacity

![DC Capacity](images/dc_capacity.png)

| Distribution Center | Capacity |
|---|---:|
| DC A | 3,000 |
| DC B | 2,000 |
| DC C | 4,000 |

## 🛒 Market Demand

![Market Demand](images/market_demand.png)

| Market | Monthly Demand |
|---|---:|
| Market A | 3,000 |
| Market B | 4,000 |
| Market C | 1,000 |
| **Total** | **8,000** |

Total production capacity and total market demand are both **8,000 units**.

## 🧮 Mathematical Model

The project uses **PuLP** to formulate a mixed-integer linear programming model.

### Objective

Minimize total transportation cost across all 15 shipping lanes.

The unit transportation costs used in the notebook are:

```text
Factories → DCs
A→A: 5    A→B: 10   A→C: 8
B→A: 9    B→B: 4    B→C: 7

DCs → Markets
A→A: 10   A→B: 6    A→C: 12
B→A: 6    B→B: 8    B→C: 9
C→A: 10   C→B: 5    C→C: 7
```

### Constraints

The optimization model enforces:

- Factory production capacities
- Distribution-center capacities
- Flow conservation at each distribution center
- Exact market-demand fulfillment
- Non-negative integer shipment quantities

## ✅ Optimal Solution

The CBC solver finds an **optimal objective value of 97,000**.

![Optimal Transportation Plan](images/optimal_transportation_plan.png)

### Factory → Distribution Center

| Route | Optimal Quantity |
|---|---:|
| Factory A → DC A | 3,000 |
| Factory A → DC B | 0 |
| Factory A → DC C | 2,000 |
| Factory B → DC A | 0 |
| Factory B → DC B | 2,000 |
| Factory B → DC C | 1,000 |

### Distribution Center → Market

| Route | Optimal Quantity |
|---|---:|
| DC A → Market A | 1,000 |
| DC A → Market B | 2,000 |
| DC A → Market C | 0 |
| DC B → Market A | 2,000 |
| DC B → Market B | 0 |
| DC B → Market C | 0 |
| DC C → Market A | 0 |
| DC C → Market B | 2,000 |
| DC C → Market C | 1,000 |

## 💡 Business Interpretation

The optimizer avoids several expensive lanes entirely and concentrates flow on the combinations that satisfy all capacity and demand constraints at minimum cost. Factory A operates at its full 5,000-unit capacity and Factory B at its full 3,000-unit capacity because total production capacity exactly matches total demand.

The solution also shows how mathematical optimization can support decisions such as **network design, transportation allocation, distribution planning, and cost reduction**.

## 🛠️ Technologies

- Python
- PuLP
- CBC MILP Solver
- Jupyter Notebook
- Matplotlib

## 📂 Repository Structure

```text
supply-chain-network-optimization/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── supply_chain_network_optimization.ipynb
└── images/
    ├── network_structure.png
    ├── optimal_transportation_plan.png
    ├── factory_capacity.png
    ├── dc_capacity.png
    └── market_demand.png
```

## 🚀 Run Locally

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd supply-chain-network-optimization
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
jupyter notebook notebooks/supply_chain_network_optimization.ipynb
```

## 📌 Conclusion

This project demonstrates how **operations research and mixed-integer linear programming** can optimize a multi-echelon supply chain. By translating production capacity, distribution capacity, market demand, and transportation costs into mathematical constraints, the model produces a feasible transportation plan with a minimum total cost of **97,000**.
