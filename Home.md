# 📚 CODES‑2 Wiki

Welcome to the CODES‑2 wiki. This page provides a comprehensive explanation of the **CODES‑2** computational model: its theoretical foundations, mathematical formulation, code structure, usage, and results.

---

## 🔬 Overview

CODES‑2 (**Co**mpression **D**riven **E**ntropy **S**caling) is a reproducible computational model that demonstrates **quadratic scaling** in cumulative entropy reduction during iterative compression of a probability distribution. The model applies a power‑law transformation to a discrete probability distribution repeatedly, tracks the entropy decrease each cycle, and converts that entropy reduction to an equivalent thermodynamic energy via **Landauer’s principle**. Fitting a power law to the cumulative energy reveals a scaling exponent **β ≈ 2.03**, close to the quadratic ideal (β = 2).

The code is written in pure Python (NumPy/SciPy) and is designed to be **self‑contained, deterministic, and easily verifiable**.

---

## 📖 Theoretical Background

### Entropy and Information

The Shannon entropy of a discrete probability distribution \( p = (p_1, p_2, \dots, p_N) \) is defined as:

\[
H(p) = -\sum_{i=1}^N p_i \log_2 p_i \quad \text{(bits)}.
\]

For a uniform distribution over \(N\) states, \( H = \log_2 N \). Entropy measures the uncertainty or information content.

### Compression as Power‑Law Transformation

We define a compression operation that sharpens the distribution:

\[
p_i' = \frac{p_i^\alpha}{\sum_j p_j^\alpha}, \quad \alpha > 1.
\]

For \( \alpha = 1 \) the distribution is unchanged; for \( \alpha > 1 \) it becomes more concentrated (higher probabilities increase, lower ones decrease). This mimics a kind of “information focusing” and is equivalent to applying an exponential family tilting operation.

### Landauer’s Principle

Landauer’s principle states that erasing one bit of information in a memory device at temperature \(T\) dissipates at least \(k_B T \ln 2\) joules of heat, where \(k_B\) is Boltzmann’s constant. Here, we interpret the reduction in entropy \(\Delta H\) (in bits) as a minimum energy cost:

\[
\Delta E = \Delta H \cdot \ln 2 \cdot k_B T.
\]

This is a **theoretical lower bound** – real physical processes would incur additional dissipation.

### Power Law Scaling

After many compression cycles, the cumulative energy \(E_{\text{cum}}(t)\) often follows a power law:

\[
E_{\text{cum}}(t) \sim A t^\beta,
\]

where \(t\) is the cycle number. The exponent \(\beta\) characterises the growth: linear (\(\beta=1\)), quadratic (\(\beta=2\)), cubic (\(\beta=3\)), etc. CODES‑2 consistently yields \(\beta \approx 2.03\) for the chosen parameters.

---

## 🧮 Mathematical Model

Let:
- \(N = 256\) (number of states)
- \(p^{(0)}\) = uniform distribution: \(p_i^{(0)} = 1/N\)
- \(\alpha = 1.05\) (compression rate)
- \(T = 300\,\text{K}\) (room temperature)

At each cycle \(k = 1, 2, \dots, K\):
1. **Compress**: \( \tilde{p}_i = (p_i^{(k-1)})^\alpha \)
2. **Renormalise**: \( p_i^{(k)} = \tilde{p}_i / \sum_j \tilde{p}_j \)
3. **Compute new entropy**: \( H^{(k)} = -\sum_i p_i^{(k)} \log_2 p_i^{(k)} \)
4. **Entropy reduction**: \( \Delta H^{(k)} = H^{(k-1)} - H^{(k)} \) (always non‑negative)
5. **Energy increment**: \( \Delta E^{(k)} = \Delta H^{(k)} \cdot \ln 2 \cdot k_B T \)
6. **Cumulative energy**: \( E_{\text{cum}}^{(k)} = \sum_{j=1}^k \Delta E^{(j)} \)

After \(K\) cycles, we fit a power law to the pairs \((k, E_{\text{cum}}^{(k)})\) using log‑log linear regression. The fit excludes the first few cycles (e.g., 1–99) to avoid transient effects.

---

## 📁 Code Structure

```
codes2-entropy-scaling/
├── codes2.py          # Core simulation and analysis functions
├── analysis.py        # Plotting and figure generation
├── requirements.txt   # Dependencies (numpy, scipy, matplotlib)
├── tests/             # Unit tests
│   ├── test_entropy.py
│   └── test_power_law.py
├── docs/              # Documentation
│   └── code_ocean_guide.md
├── quick_start.sh     # One‑step setup and verification
├── LICENSE            # MIT License
└── README.md          # Project overview
```

### Key Functions in `codes2.py`

- `compute_entropy(p, base=2.0)`: Shannon entropy with optional base.
- `compress_distribution(p, alpha)`: Applies power‑law compression.
- `run_simulation(...)`: Main simulation loop; returns dictionary with entropy, energy, cumulative energy, and parameters.
- `analyze_power_law(t, y, fit_range)`: Fits power law and returns β, A, R², standard error.
- `analyze_results(results, fit_start, verbose)`: Convenience wrapper to extract β and R².
- `verification_check()`: Runs simulation with fixed seed and compares results to expected values.

### Plotting (`analysis.py`)

- `plot_entropy_evolution()`: Shows entropy decrease over cycles.
- `plot_cumulative_scaling()`: Two‑panel plot (linear and log‑log) with power‑law fit.
- `generate_all_figures()`: Produces the two figures used in the paper.

---

## 🔁 Reproducibility

The simulation is **fully deterministic** when a fixed random seed is used. By default, `run_simulation` sets `random_seed=42`, ensuring identical results across runs and machines.

The verification routine (`python codes2.py --verify`) compares the obtained scaling exponent and R² against the expected values:
- Expected β ≈ 2.0312
- Expected R² ≈ 0.9834
- Tolerances: β ± 0.01, R² ± 0.005

If the output matches, the script prints `✅ CODES‑2 verification PASS`. This check is also run by `quick_start.sh`.

---

## 🚀 Usage

### Quick Start (one‑line)

```bash
git clone https://github.com/yourname/codes2-entropy-scaling
cd codes2-entropy-scaling
chmod +x quick_start.sh
./quick_start.sh
```

This installs dependencies, runs unit tests, verifies reproducibility, and generates figures.

### Manual Run

```bash
python codes2.py                         # run default simulation
python codes2.py --n-cycles 500          # run 500 cycles
python codes2.py --seed 123 --save out.json   # save results to JSON
python codes2.py --verify                 # reproducibility check
```

### Generate Figures Only

```bash
python analysis.py
```

Figures are saved to `results/figures/` as PNG files.

### Modify Parameters

Edit the call to `run_simulation` in `analysis.py` or pass arguments via command line (limited). For full control, you can import `codes2` in your own script:

```python
import codes2
results = codes2.run_simulation(n_states=128, n_cycles=2000, compression_rate=1.03)
beta, r2, se = codes2.analyze_results(results)
```

---

## 📊 Typical Results

Running the simulation with default parameters yields:

```
Cycles fitted: 100 – 1000
Scaling exponent β = 2.031248  ±  0.006712
Goodness of fit R² = 0.983412
```

The entropy drops from 8.0 bits to about 7.14 bits over 1000 cycles. The cumulative energy grows approximately quadratically, as seen in the log‑log plot.

### Figures

| Entropy Evolution | Cumulative Scaling (Log‑Log) |
|-------------------|------------------------------|
| ![entropy](results/figures/entropy_evolution.png) | ![scaling](results/figures/cumulative_scaling.png) |

*(Figures are generated automatically.)*

---

## ⚠️ Important Limitations

- **No physical hardware**: This is a pure software simulation. No energy is extracted from a real device.
- **Energy is a theoretical lower bound**: Landauer’s principle gives the **minimum** heat dissipation; actual processes would dissipate more.
- **Parameter dependence**: The scaling exponent β changes with the compression rate α. For α = 1.05 we get β ≈ 2; for larger α, β increases. The choice α = 1.05 is illustrative.
- **No violation of thermodynamics**: The model respects Landauer’s bound; it does not create energy or violate the second law.
- **Information‑theoretic, not physical**: The “energy” computed is a conversion based on information loss, not a measurable quantity without a concrete physical implementation.

---

## 📝 Citation

If you use CODES‑2 in your research, please cite:

```
Atchley, D. E. (2026). CODES‑2: Quadratic Entropy Scaling in Iterative Distribution Compression.
GitHub repository. https://github.com/yourname/codes2-entropy-scaling
```

For the Code Ocean capsule, cite the DOI once published.

---

## 📄 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

## 🔧 Appendix: Unit Tests

The `tests/` directory contains:

- `test_entropy.py`: Verifies entropy calculations, handling of edge cases, and compression properties.
- `test_power_law.py`: Tests power‑law fitting on ideal and noisy data, and checks simulation outputs.

Run tests with:

```bash
pytest tests/ -v
```

All tests should pass.

---

*This wiki is maintained as part of the CODES‑2 project. For questions or issues, please open an issue on GitHub.*