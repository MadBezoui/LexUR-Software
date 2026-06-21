# LexUR (Leximax Universal-Regret)

LexUR is a robust, parameter-free multicriteria decision support framework. It ranks feasible alternatives by computing the lexicographically sorted vector of normalized regrets over an explicit family of monotone probes. 

Instead of relying on a single, fragile preference vector or generating computationally expensive Pareto fronts, LexUR evaluates candidates against a defined class of rational decision functions. It returns a highly robust recommendation along with an auditable "regret certificate."

## Features
- **Parameter-Free Aggregation:** No need to specify ex-ante weights or a single reference point.
- **Direct Optimization:** Computes the exact robust solution sequentially without needing to approximate or explore the full Pareto front.
- **Auditable Certificates:** Returns a labelled regret profile indicating which criteria coalitions constrain the decision.
- **Pareto Compatibility:** Guaranteed to never select strongly dominated solutions.
- **Interval Bounding Layer:** Features rigorous interval-based stability sets when exact normalization bounds (Nadir points) are uncertain.

## Installation

You can install LexUR directly from source. Requires Python 3.11+.

```bash
git clone https://github.com/MadBezoui/LexUR-Software.git
cd LexUR-Software
pip install -e .
```

Dependencies include `numpy`, `scipy`, `pandas`, `pyarrow`, `matplotlib`, `PyYAML`, and `PuLP`.

## Quick Start

The core functionality lives within the `lexur.methods` and `lexur.directopt` modules.

```python
import numpy as np
from lexur.directopt import lexur_direct_milp

# Example: 3 alternatives, 4 minimization objectives
# Provide the raw objective matrix Y (rows=alternatives, cols=objectives)
Y = np.array([
    [10, 20,  5,  8],
    [12, 15, 10,  6],
    [15, 10,  8, 12]
])

# Define exact minimum (ideal) and maximum (nadir) bounds for normalization
y_min = np.min(Y, axis=0)
y_max = np.max(Y, axis=0)

# Run direct LexUR MILP optimization
solution_index, regret_vector = lexur_direct_milp(
    Y, 
    y_min, 
    y_max, 
    probe_type="linear"
)

print(f"Optimal Alternative Index: {solution_index}")
print(f"Lexicographic Regret Profile: {regret_vector}")
```

## Running Tests

The package includes a comprehensive `pytest` suite validating the continuous solver, exact mathematical guarantees, and stochastic extensions.

```bash
pip install -r requirements-dev.txt
pytest tests/
```

## Architecture
- `lexur/methods.py`: Discrete LexUR implementations and robust baselines (e.g., Minimax Regret, SMAA, TOPSIS).
- `lexur/directopt.py`: Exact sequential continuous formulations (LP and MILP).
- `lexur/smartgrid.py`: Example 6-objective stochastic economic dispatch application.
- `lexur/families.py`: Preference generators for empirical benchmarking.
