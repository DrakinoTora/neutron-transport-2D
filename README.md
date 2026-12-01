# MC-neutron-sim

Monte Carlo simulation of neutron transport in a layered 2D geometry, using energy-dependent cross-section data (JEFF-4.0). Written by Ahmad Zulkifli Mahfuz as a Nuclear Computation course assignment (2025).

Video walkthrough: <https://youtu.be/-kWfaEu_GZU>

> **Important:** the current numerical results are not physically correct. Read [Limitations and Known Issues](#limitations-and-known-issues) before using any numbers.

## Geometry

Three layers, B – A – B. The z direction is treated as infinite.

```
 y
 45 ┌──────────────┬─────┬──────────────┐
    │      B       │  A  │      B       │
    │     Iron     │ Pb  │     Iron     │
  0 └──────────────┴─────┴──────────────┘
    0             45    60            105   x (cm)
```

| Parameter | Value |
| --- | --- |
| Material A (source) | Lead, Pb-208 |
| Material B | Iron, Fe-56 |
| `a` (thickness of A) | 15 cm |
| `b` (thickness of each B layer) | 45 cm |
| `c` (height) | 45 cm |

## Simulation Model

- **Source:** neutrons are born uniformly within material A.
- **Initial energy:** Watt spectrum, sampled by rejection over 0–15 MeV:

  $$p(E) = 0.453\ e^{-1.036E}\ \sinh\sqrt{2.29E} \qquad (E\ \text{in MeV})$$

- **Direction:** uniform random angle from 0 to 2π in the x–y plane.
- **Distance to collision:** $d = -\ln R / \Sigma_t$
- **Material boundaries:** the neutron is moved to the boundary, then the distance is resampled with the new material's cross section.
- **Scattering:** probability $\Sigma_s / \Sigma_t$, with a new random direction and an energy update:

  $$\frac{E_2}{E_1} = \frac{(1+\alpha) + (1-\alpha)\cos\phi}{2}, \qquad \alpha = \left(\frac{A-1}{A+1}\right)^2$$

### Two modes

| Mode | Setting | Behavior |
| --- | --- | --- |
| Analog | `analog = True` | Each collision ends in either scattering or absorption |
| Non-analog | `analog = False` | Implicit capture (the neutron weight is reduced) with Russian roulette (weight cutoff 0.001, kill probability 0.5). Tracking stops when E < 0.025 eV |

The full flowchart (labels in Indonesian) is in [`FlowChartMC.png`](FlowChartMC.png), with its source in `FlowChartMC.vsdx`.

![Flowchart](FlowChartMC.png)

## Repository Contents

| File | Description |
| --- | --- |
| `Tugas_Pengganti_UAS_519179.ipynb` | Main notebook (saved with 100 particles, non-analog) |
| `Tugas_Pengganti_UAS_519179 _analog.ipynb` | Results for 100,000 particles, analog |
| `Tugas_Pengganti_UAS_519179 _nonanalog.ipynb` | Results for 100,000 particles, non-analog |
| `Tugas Pengganti UAS - 2025.pdf` | Assignment description (in Indonesian) |
| `FlowChartMC.png`, `FlowChartMC.vsdx` | Flowchart |
| `data/<MAT>-<MT>.html` | Cross-section data |

## Cross-Section Data

From the **JEFF-4.0** library: tables of energy (eV) against **microscopic cross section (barn)** with linear interpolation.

Data files are in the `data/` folder. File names follow `MAT-MT.html`, where `MT = 1` is total and `MT = 2` is elastic scattering.

| Nuclide | MAT | Total | Elastic | Maximum energy | Used |
| --- | --- | --- | --- | --- | --- |
| Be-9 | 425 | `425-1.html` | `425-2.html` | 20 MeV | No |
| C-12 | 600 | `600-1.html` | `600-2.html` | 150 MeV | No |
| Fe-56 | 2631 | `2631-1.html` | `2631-2.html` | 150 MeV | Yes (B) |
| Pb-208 | 8237 | `8237-1.html` | `8237-2.html` | 20 MeV | Yes (A) |

The minimum energy of every table is 1e-5 eV. The difference between total and elastic is treated as absorption, which includes other reactions such as inelastic scattering.

Note: in the code, the variables `E_Al_*` and `Sig_Al_*` actually hold **iron** data, not aluminum.

## Usage

```bash
git clone https://github.com/DrakinoTora/MC-neutron-sim.git
cd MC-neutron-sim

python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy matplotlib pandas beautifulsoup4 jupyter

jupyter notebook Tugas_Pengganti_UAS_519179.ipynb
```

Run all cells in order from the repository folder, since the data files are read using relative paths.

Settings are in the simulation cell:

```python
a = 15              # Pb thickness (cm)
b = 45              # Fe thickness (cm)
c = 45              # height (cm)
partikel = 100      # number of neutrons
analog = bool(0)    # 1 = analog, 0 = non-analog
```

Start with a small number of particles. In the saved results, 100,000 particles took about 45 minutes (analog) and 20 minutes (non-analog). Run time depends on the computer.

To use Be or C, swapping the files is not enough. Also change the `material` dictionary in `extrac_data()`, the mass numbers in `pos_particle()`, and the data loading in the simulation cell.

## Output

- Fraction of neutrons absorbed in A and B, and fraction escaping
- Energy histograms of source neutrons and escaping neutrons
- Tracks of the first 50 neutrons (green: escaped, red: absorbed in A, yellow: absorbed in B)

Definitions used in the output: "escaped from material A" = transmission + absorption in B. "Escaped from material B" = all neutrons leaving the assembly.

## Saved Results

100,000 neutrons. **These numbers come from code with the issues listed below**, so do not use them as a reference.

| Quantity (fraction) | Analog | Non-analog |
| --- | --- | --- |
| Absorbed in A | 0.538 | 0.170 |
| Absorbed in B | 0.277 | 0.197 |
| Left the assembly | 0.185 | 0.177 |
| **Total** | **1.000** | **0.544** |

## Limitations and Known Issues

### Affecting results

1. **Microscopic cross sections are used as macroscopic ones.** The code uses the values in barns directly as Σ (cm⁻¹). It should be $\Sigma = N\sigma$, with $N = \rho N_A / A$. Using the densities in the assignment description, N ≈ 0.0847 (Fe) and 0.0329 (Pb) atoms/(barn·cm). As a result, the distances between collisions are far too short.
2. **Weight is not conserved in non-analog mode.** `w` is multiplied by $P_s$ before absorption is computed. The absorbed fraction should use the old weight: `w_old * (1 - P_scatter)`. The weight remaining when tracking stops at the energy cutoff is also not recorded. This is why the non-analog fractions do not add up to about 1.
3. **Neutrons can skip over layer A.** If a single step goes from the left B layer straight to the right one, the neutron is moved to the right boundary without interacting with the lead.

### Affecting output

4. **The "escaped from material B" histogram is always empty.** `pass_material[0]` is a string, but it is compared with the numbers `1` and `3`.
5. **Particle tracks omit the exit point.** The line for an escaping neutron stops at the previous point.
6. The flowchart shows the energy conversion as `10e6`. The code uses `1e6`, which is correct.

### Model simplifications

- Directions are confined to the x–y plane, not isotropic in 3D.
- The scattering angle is sampled uniformly and also used as the new direction.
- Inelastic scattering, fission, and thermal motion of nuclei are not modeled.
