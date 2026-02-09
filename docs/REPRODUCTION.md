# Reproduction Guide

This document provides step-by-step instructions for reproducing all results in the paper **"Constraint Topology and Phase Transitions in Boolean Satisfiability: The Backtracking Ratio as a Complexity Order Parameter"**.

---

## System Requirements

- **Python:** 3.8 or higher
- **RAM:** 4 GB minimum
- **Disk Space:** 500 MB
- **OS:** Linux, macOS, or Windows
- **Estimated Total Time:** ~30 minutes

---

## Setup

### 1. Clone Repository

```bash
git clone https://github.com/rchshtr/backtracking-ratio-measurements.git
cd backtracking-ratio-measurements
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Verify Installation

```bash
python -c "import numpy, scipy, matplotlib, pandas, networkx; print('✓ All dependencies installed')"
```

---

## Reproducing Paper Figures

### Figure 1: Backtracking Ratio as Order Parameter

**Paper Reference:** Figure 1  
**File:** `figures/figure2_ksat.py`  
**Time:** ~30 seconds

```bash
cd figures
python figure2_ksat.py
```

**Output:** `figure2_ksat.pdf` (phase transition plot)

**Expected Result:** Sharp transition at εc ≈ 0.67, decision count jumping from ~1 to ~135

---

### Figure 2: Percolation Mechanism

**Paper Reference:** Figure 2  
**File:** `figures/figure6_mechanism.py`  
**Time:** ~10 seconds

```bash
python figure6_mechanism.py
```

**Output:** `figure6_mechanism.pdf` (schematic diagram)

**Expected Result:** Three-panel diagram showing constraint percolation mechanism

---

## Reproducing Paper Tables

### Table 1: P/NP Separation via Backtracking Ratio

**Paper Reference:** Table 1  
**Data File:** `data/verified_calculations.json`

```bash
cd ../data
python -c "import json; print(json.load(open('verified_calculations.json', 'r'))['table1'])"
```

**Expected Output:**
```
Problem Class | ℛ (Backtracking Ratio) | Decision Count
2-SAT (P)     | ≈ 0.00                 | ~40
3-SAT (NP)    | ≈ 1.00                 | ~500
```

---

### Table 2: Phase Transition Data

**Paper Reference:** Table 2  
**Data File:** `data/hybrid_sat_raw_data.json`

```bash
python -c "import json; data = json.load(open('hybrid_sat_raw_data.json', 'r')); print('ε=0.0: decisions={}'.format(data['epsilon_0.0']['decisions'])); print('ε=0.67: decisions={}'.format(data['epsilon_0.67']['decisions'])); print('ε=1.0: decisions={}'.format(data['epsilon_1.0']['decisions']))"
```

**Expected Output:**
```
ε=0.0: decisions=1.0
ε=0.67: decisions=3.9
ε=1.0: decisions=135.0
```

---

## Reproducing The 10 Mechanism Tests

All mechanism tests follow the same pattern:

```bash
cd ../mechanism_tests
python testXX_name.py
```

### Test #1: Percolation

```bash
python test01_percolation_analysis.py
```

**Runtime:** ~90 seconds  
**Output:** `percolation_validation.pdf` + `percolation_data.json`  
**Expected Result:** G(ε) = 1.0 for all ε > 0 (percolation threshold ≪ 0.67)

---

### Test #2: Replica Symmetry Breaking

```bash
python test02_survey_propagation.py
```

**Runtime:** ~120 seconds  
**Output:** `rsb_transition.pdf` + `rsb_analysis_data.json`  
**Expected Result:** Σ ≈ 0 everywhere (no RSB transition at εc)

---

### Test #3: Branching Factor

```bash
python test03_branching_factor_analysis.py
```

**Runtime:** ~60 seconds  
**Output:** Branching factor b ≈ 2 (constant across ε)

---

### Test #4: Rigidity Index

```bash
python test04_frustration_analysis.py
```

**Runtime:** ~90 seconds  
**Output:** `frustration_mechanisms.pdf` + `frustration_analysis_data.csv`  
**Expected Result:** R > 6 everywhere (always overconstrained)

---

### Test #5: Symmetry Breaking

```bash
python test05_symmetry_breaking_audit.py
```

**Runtime:** ~90 seconds  
**Output:** `symmetry_breaking_mechanism.pdf` + `symmetry_breaking_data.csv`  
**Expected Result:** Δσ = 0 everywhere (perfect skew-symmetry preserved)

---

### Test #6: Coherence Length

```bash
python test06_coherence_length_analysis.py
```

**Runtime:** ~90 seconds  
**Output:** `coherence_mechanism.pdf` + `coherence_analysis_data.csv`  
**Expected Result:** ξ ≈ n everywhere (always globally entangled)

---

### Test #7: Chaos/Dynamics

```bash
python test07_decision_backaction_analysis.py
```

**Runtime:** ~90 seconds  
**Output:** `dynamics_mechanism.pdf` + `dynamics_analysis_data.csv`  
**Expected Result:** ΔS < 0, λ ≈ 0 everywhere (always dynamically stable)

---

### Test #8: Cluster Shattering

```bash
python test08_cluster_shattering_fast.py
```

**Runtime:** ~120 seconds  
**Output:** `shattering_fast.pdf` + `shattering_fast.csv`  
**Expected Result:** ~15 clusters at ALL ε, q ≈ 0.59 constant

---

### Test #9: Topological Entrapment

```bash
python test09_topological_entrapment_analysis.py
```

**Runtime:** ~180 seconds  
**Output:** `topological_entrapment.pdf` + `topological_entrapment.csv`  
**Expected Result:** ⟨D⟩ = 1 everywhere (immediate conflicts, no trapdoors)

---

### Test #10: Conflict Width

```bash
python test10_conflict_width_analysis.py
```

**Runtime:** ~180 seconds  
**Output:** `conflict_width.pdf` + `conflict_width.csv`  
**Expected Result:** W ≈ 1.5 everywhere (no parallel contradiction explosion)

---

## Running All Tests Sequentially

```bash
cd mechanism_tests
for test in test*.py; do
    echo "Running $test..."
    python "$test"
done
```

**Total Runtime:** ~15 minutes

---

## Reproducing Thermodynamic Analysis

### Landauer Bound Calculation

```bash
cd ../thermodynamic_analysis
python landauer_bound.py
```

**Expected Output:**
```
135 kBT Calculation:
  Bits erased: B = ℛ × D = 1.0 × 135 = 135 bits
  Energy: E = B × kBT ln(2) = 135 × kBT × 0.693
  At T = 300K: E ≈ 5.6 × 10^-19 J
```

---

## Verification Checklist

After running all scripts, verify:

- [ ] `figures/figure2_ksat.pdf` exists and shows sharp transition at ε ≈ 0.67
- [ ] `figures/figure6_mechanism.pdf` exists (3-panel percolation diagram)
- [ ] All 10 mechanism test outputs generated (PDFs + CSV/JSON data)
- [ ] Thermodynamic calculation yields E ≈ 135 kBT

---

## Troubleshooting

### Import Errors

```bash
pip install --upgrade numpy scipy matplotlib pandas networkx
```

### Memory Issues

If tests crash due to memory:
- Reduce instance count in test scripts (edit `n_instances` variable)
- Run tests individually instead of batch mode

### Random Seed Verification

All tests use `seed=42`. To verify:

```bash
grep -r "seed=42" mechanism_tests/
grep -r "np.random.seed(42)" mechanism_tests/
```

---

## Contact

For reproduction issues:
- **Email:** rchshtr@entelec.ai
- **GitHub Issues:** https://github.com/rchshtr/backtracking-ratio-measurements/issues

---

**Last Updated:** February 8, 2026
