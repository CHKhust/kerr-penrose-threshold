# A Global Spin Threshold for Energy Extraction by Particle Collisions in Kerr Spacetime

**Hao-Kang Chen, Pan-Pan Wang and Cheng-Gang Shao**  
Companion code and numerical data · Version 3.2

Can repeated collisions extract rotational energy from a Kerr black hole at arbitrarily low spin? Negative-energy orbits exist at every nonzero spin, but a particle arriving from infinity must first reach a suitable state. The paper accounts for every collision needed to prepare that state, including collisions outside the ergoregion.

For neutral test particles in a fixed subextremal Kerr exterior, a finite reaction network can return more energy to infinity than it receives if and only if

$$
a = \frac{J_{\rm BH}}{M^2} > \frac{1}{\sqrt{2}}.
$$

At or below threshold, any negative-energy capture is outweighed by positive energy entering the hole. Above threshold, a single elastic collision of two equal-mass particles suffices. These statements concern kinematic accessibility. They do not predict collision rates or constrain electromagnetic extraction.

## Reproduce the results

The reference environment uses Python 3.12.7. Run the following commands in a terminal with Git and Python 3.12 installed.

```bash
git clone https://github.com/CHKhust/kerr-penrose-threshold.git
cd kerr-penrose-threshold
python -B reproduce.py --verify-only
python -m pip install -r requirements.txt
python -B reproduce.py --figures
```

If you downloaded a ZIP, extract it and run the last three commands from the directory containing `reproduce.py`. The integrity check uses only the Python standard library. All calculations run offline once the dependencies are installed. Keep Python assertions enabled.

| Command | What it checks |
| --- | --- |
| `python -B reproduce.py --verify-only` | Checks the release files against `SHA256SUMS.txt`. |
| `python -B reproduce.py` | Runs the symbolic and numerical checks, regenerates 12 CSV tables and compares all 7,616 rows with the reference data. |
| `python -B reproduce.py --figures` | Runs the same checks and writes four vector PDFs to `build/regenerated/`. |

A successful full run ends with `ALL CHECKS PASSED`. The runner works in a temporary directory and leaves the reference tables and figures unchanged. The original plots use Times New Roman. On systems without that font, the plotting code uses STIXGeneral, so text spacing can differ.

## Figures and source data

| Figure | Physical question | Data |
| --- | --- | --- |
| [1 · Photon orbits](figures/threshold.pdf) | When can an incident photon turn inside the ergoregion? | [Turning points](data/turning.csv) and analytic Kerr radii |
| [2 · Horizon fluxes](figures/constraints.pdf) | Which locally admissible capture pairs cannot be prepared from infinity? | [Bounds](data/bounds.csv), [coefficients](data/coefficient.csv), [photon pairs](data/exclusions.csv) |
| [3 · Elastic scattering](figures/elastic.pdf) | How does the escaping energy vary with scattering angle at fixed incident conditions? | [Geodesics](data/elastic_paths.csv), [angular intervals](data/angles.csv) |
| [S1 · Free excursion](figures/return.pdf) | Can a product leave the ergoregion and return before a second reaction? | [Endpoint momenta](data/return.csv), [trajectories](data/paths.csv) |

## Conventions and checks

We use geometrized units with G=c=M=1G=c=M=1. All initial particles come from the same asymptotic region. Between reactions they follow future-directed timelike or null geodesics. Each reaction conserves four-momentum locally.

The recovery ratio is η=Eesc/Ein\eta=E_{\rm esc}/E_{\rm in}. Count the Killing energy of each incident particle once, including rest energy. Exclude freely scattered spectators from both sums. Bound remnants are tracked separately from escaping and captured products.

The [inclined-collision grid](data/elastic.csv) holds the total Carter azimuthal component Vtot=U0V_{\rm tot}=U_0 fixed. Away from the equator, VV generally differs from U=L−aeU=L-ae. The [tilt regression](checks/tilt.py) checks the 81 perturbed or central cases against the tabulated energies and recovers a minimum fractional gain of 0.0044001440.

See [Verification methods](docs/METHODS.md) for the equations and independent checks, and [Data dictionary](docs/DATA.md) for file definitions, normalizations and numerical tolerances.

## Citation

Please cite the accompanying paper and identify the exact commit used for your calculations. Author and version metadata are provided in [CITATION.cff](CITATION.cff).

Chen, H.-K., Wang, P.-P., and Shao, C.-G. *A Global Spin Threshold for Energy Extraction by Particle Collisions in Kerr Spacetime*. [Code and numerical data](https://github.com/CHKhust/kerr-penrose-threshold), version 3.2.

## Provenance

All tables are generated from the model equations and specified initial conditions. No observational data are required. The authors directed the calculations and verification. OpenAI Codex assisted with code development, analytic checks, and figure preparation.
