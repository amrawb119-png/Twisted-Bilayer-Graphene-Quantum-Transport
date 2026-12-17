# Twisted Bilayer Graphene

### Resonance-resolved quantum transport, spectral structure and electronic thermoelectric response

**Amr Abdelwahab** | Computational condensed matter physics | Tight-binding · NEGF · Landauer–Büttiker transport

Atomistic quantum transport in a finite, 728-orbital twisted bilayer graphene ribbon, formulated through retarded Green functions, the Caroli transmission identity and Landauer–Büttiker transport. The project examines resonance-resolved electronic conduction, spectral localization, contact coupling and electronic thermoelectric response through a reproducible numerical implementation.

**Contact configuration:** silicon (Si) source → 728-orbital twisted bilayer graphene → indium antimonide (InSb) drain. Both contacts are represented by diagonal wide-band self-energies.

**[Download the complete research archive (version 5.1)](Bilayer_Graphene_GitHub_v5_1.zip)** — includes the original Hamiltonian, Python scripts, all 40 PNG/PDF figures, raw numerical data and a full figure catalogue.

![Numerical results overview](Bilayer_40_figures_overview.jpg)

## Key results at a glance

| Observable | Numerical result | Conditions |
|---|---:|---|
| Hamiltonian size | 728 × 728 | 38,328 nonzero coefficients; exactly Hermitian |
| Isolated spectrum | −11.633369 to 5.866459 eV | Finite-device eigenvalues |
| Peak sampled transmission over the broad energy grid | 1.121554 | 8,001 samples, η = 10⁻⁸ eV; sum over channels per spin |
| Leading sampled transmission eigenchannel | 0.936399 | Bias-window grid, η = 10⁻⁸ eV |
| Current at 300 K | 0.476262 µA | η = 10⁻¹² eV, Δμ = 1.015 eV |
| Current at 1000 K | 0.487680 µA | Same conditions; upper grid endpoint |
| Direct vs projected solver discrepancy | 1.98 × 10⁻¹⁷ | Five tested energies, η = 10⁻⁵ eV |
| Small-regulator current discrepancy | 2.93 × 10⁻⁷ µA | η = 10⁻¹⁰ vs 10⁻¹² eV, 201 temperatures |

The transmission is the sum of up to eight eigenchannel probabilities, so a total transmission greater than one is allowed. The figures distinguish sampled maxima from continuous-energy extrema and isolated-device spectra from open-system response.

## Physical model

The supplied Hamiltonian `data/Hreal.txt` contains 38,328 nonzero real matrix elements. All 728 orbitals and all supplied coefficients are retained; the matrix is exactly symmetric. The original source and drain each couple to eight orbitals (zero-based indexing):

```python
source = [0, 3, 178, 181, 396, 399, 574, 577]
drain  = [174, 177, 352, 355, 568, 572, 724, 727]
```

| Reservoir | Reservoir material label | Chemical potential | Broadening per orbital | Contact rank |
|---|---|---:|---:|---:|
| Source | Silicon (Si) | 1.100 eV | 0.020 eV | 8 |
| Drain | Indium antimonide (InSb) | 0.085 eV | 0.020 eV | 8 |

The chemical-potential difference is 1.015 eV (equivalent to an applied bias of 1.015 V in this model). The material names and chemical potentials are taken directly from the original Python script. No microscopic Si or InSb electrode Hamiltonian, surface Green function, semiconductor doping model, band alignment or interface chemistry is supplied. Therefore, the labels identify reservoirs rather than material-specific predictions. Energies are treated as eV; no rescaling of the matrix is performed. These chemical potentials are model inputs, not an independently established semiconductor band alignment.

Within the wide-band approximation, the retarded Green function and Caroli transmission are

$$G^r(E)=[(E+i\eta)I-H+i(\Gamma_S+\Gamma_D)/2]^{-1},$$

$$\mathcal T(E)=\operatorname{Tr}[\Gamma_S G^r\Gamma_D G^a]=\gamma^2\sum_{i\in S,j\in D}|G^r_{ij}|^2.$$

The spin-degenerate Landauer current (with energy integrated in eV) is

$$I(T)=\frac{2e^2}{h}\int \mathcal T(E)[f(E,\mu_S,T)-f(E,\mu_D,T)]\,dE,$$

$$f(E,\mu,T)=[1+\exp((E-\mu)/(k_BT))]^{-1}.$$

Here the prefactor is in A/V and the numerical eV integration corresponds to volts for an elementary charge. The spin factor is not included in the plotted transmission. At finite eta the imaginary regulator also introduces artificial absorption; its influence is quantified rather than interpreted as a measured scattering rate.

## Numerical method

A single Hermitian eigendecomposition constructs the isolated contact-projected resolvent $g_C=P_C[(E+i\eta)I-H]^{-1}P_C^\dagger$. Dyson's identity then gives

$$G_C=(I+i\gamma g_C/2)^{-1}g_C.$$

Only a 16 × 16 system must be solved per energy after the initial eigendecomposition. Direct 728-dimensional solves independently check the contact-projected transmission. Complex poles of the contact-dressed Hamiltonian guide composite Gauss–Legendre quadrature to resolve narrow resonances. Current is evaluated at 5 K intervals from 0 to 600 K, for four positive regulators. The integral is truncated 2 eV beyond each chemical potential, where Fermi tails at 600 K are negligible. Orders 8 and 16 provide an integration sensitivity check. The uniform transmission plots have finite energy resolution and do not resolve every narrow resonance; the current uses a different, pole-refined quadrature.

## Energy resolution and transmission resonances

The full spectrum is sampled from −10 to +10 eV in steps of 2.5 meV. A controlled comparison with a 100 meV grid uses the same Hamiltonian, contact matrices and regulator, changing only the energy sampling. Figure 40 shows why narrow resonances may appear or disappear between grids.

| η (eV) | Maximum, 8,001 samples | Maximum, 200 samples |
|---:|---:|---:|
| 10⁻⁸ | 1.121554 | 0.846538 |
| 10⁻⁵ | 1.105172 | 0.782410 |
| 0.00247 | 0.121232 | 0.031282 |
| 0.008 | 0.017396 | 0.009015 |

The coarse grid covers −10 to 9.9 eV; the dense grid includes +10 eV. These maxima are discrete samples. Current integrals use pole-refined quadrature, not either uniform grid. The numerical regulator is distinct from the physical contact broadening.

## Quantitative results

For eta = 1e-8 eV:

| Temperature (K) | Current (µA) |
|---:|---:|
| 0 | 0.464566 |
| 100 | 0.473221 |
| 150 | 0.474948 |
| 200 | 0.475607 |
| 300 | 0.476238 |
| 600 | 0.478419 |

- Closed-device eigenvalue range: −11.633369 to 5.866459 eV.
- Maximum difference between direct and projected transmission at five tested energies: 1.98e-17 (eta = 1e-5 eV).
- Maximum current difference between the two quadrature orders: 1.31e-6 µA at eta = 1e-8 eV.
- All 22 transport and data-consistency tests pass (9 baseline, 11 extended and 2 grid checks).

| eta (eV) | I(0 K), µA | I(600 K), µA |
|---:|---:|---:|
| 1e-8 | 0.464566 | 0.478419 |
| 1e-5 | 0.443376 | 0.457112 |
| 0.00247 | 0.041659 | 0.043760 |
| 0.008 | 0.012438 | 0.012907 |

For each of the four regulators, the largest sampled current occurs at the upper boundary, 600 K. This does not establish a global maximum beyond that interval. The extended analysis below probes much smaller positive regulators; the strict zero-regulator limit is not proven.

## Extended transport analysis

The same original 728-orbital Hamiltonian and contact indices are retained. The extended calculation covers 201 temperatures from 0 to 1000 K, eight positive regulators (10⁻¹² to 8 × 10⁻³ eV), and five contact broadenings (0.005–0.1 eV). The integration interval is [−1.5, 2.7] eV; pole-refined Gauss–Legendre quadrature resolves narrow resonances, with explicit split points at both original chemical potentials. Orders 16 and 24 are compared at η = 10⁻¹² and 10⁻⁸ eV.

### Near-coherent current

| Temperature (K) | Current at η = 10⁻¹² eV (µA) |
|---:|---:|
| 0 | 0.464589734 |
| 100 | 0.473245128 |
| 150 | 0.474971966 |
| 200 | 0.475631367 |
| 300 | 0.476261802 |
| 600 | 0.478443264 |
| 1000 | 0.487680147 |

- Largest sampled current: **0.487680147 µA at 1000 K** (the upper boundary of the grid, not a global maximum).
- Maximum difference between η = 10⁻¹⁰ and 10⁻¹² eV: 2.9295 × 10⁻⁷ µA.
- Maximum difference between η = 10⁻⁸ and 10⁻¹² eV: 2.5680 × 10⁻⁵ µA.
- Maximum quadrature-order difference at η = 10⁻¹² eV: 3.9003 × 10⁻⁸ µA.
- Strongest sampled transmission eigenchannel at η = 10⁻⁸ eV: 0.936399 at E = 0.612097231 eV. This is a sampled resonance, not an exhaustive continuous-energy maximum.

The largest sampled current occurs at the upper boundary of the extended temperature grid. Convergence across small positive regulators supports the reported numerical trends for the specified model. At high temperature this remains an elastic, fixed-Hamiltonian calculation, not a prediction incorporating thermal structural changes or electron–phonon scattering. The integration interval excludes far Fermi tails; the strict zero-regulator limit is not established analytically.

### Voltage dependence and thermoelectric response

The symmetric bias sweep varies V from 0 to 1.6 V at fixed mean chemical potential 0.5925 eV and temperatures from 25 to 600 K. Chemical potentials shift by ±V/2 in numerical eV units. The Hamiltonian is held fixed, not recomputed electrostatically. Differential conductance is evaluated through derivatives of the Fermi occupations and checked against finite differences at 600 K.

The spin-independent transmission defines linear-response moments

$$L_n(\mu,T)=\int(E-\mu)^n\mathcal T(E)(-\partial_E f)\,dE.$$

With numerical energies in eV, $G=G_0L_0$ (S), $S=-L_1/(TL_0)$ (V/K), and $\kappa_e=(G_0/T)(L_2-L_1^2/L_0)$ (W/K), with $G_0=2e^2/h$. The power factor $GS^2$ is a two-terminal electronic quantity, not a bulk conductivity. Phonon thermal transport is excluded. Chemical-potential variation does not represent a self-consistent gate-voltage model.

### Spectral and contact analyses

Transmission eigenchannels are squared singular values of $\gamma G^r_{SD}$. Contact sweeps vary gamma while keeping H fixed. The energy-resolved current is shown through integrated quadrature bins and cumulative contributions. Closed LDOS uses 10 meV Lorentzian broadening in the extended map; open LDOS is computed from the retarded resolvent. Orbital indices are used because atomic coordinates were not supplied.

All 22 transport and data-consistency tests pass, including original matrix identity, eigenchannel bounds and direct transmission sums, small-regulator convergence, quadrature refinement, conductance finite differences, positivity of electronic thermal conductance and LDOS, and completeness of contact probabilities. The input matrix and original script are preserved byte-for-byte.

## Scope of the contact model

The wide-band self-energy $\Sigma_\alpha^r=-i\Gamma_\alpha/2$ does not resolve electrode surface or boundary states, propagating/evanescent lead modes, or energy-dependent electrode density of states. A microscopic extension would require lead Hamiltonians and interface coupling matrices to evaluate $\Sigma_\alpha^r(E)=V_{C\alpha}g_\alpha^r(E)V_{\alpha C}$. The finite graphene Hamiltonian may support localized states; without coordinates, the reported LDOS and IPR do not establish spatial edge-state character.

## Implementation and numerical consistency

The solver reads the full supplied matrix, checks Hermiticity, evaluates the nonnegative Caroli transmission for diagonal contact broadenings, and uses a numerically stable Fermi–Dirac distribution. A contact-projected resolvent replaces repeated full matrix inversions without changing the model. The unchanged source script is retained in `original/` for provenance, not as the recommended executable workflow. The fixed row count in that script omitted five entries and broke Hermiticity; the cross-index Green-function product is equivalent to the modulus squared only when the Green matrix is symmetric. The earlier occupation expression also contained an extra reciprocal and undefined names. The current workflow reads every matrix coefficient, uses the nonnegative Caroli trace and evaluates stable Fermi–Dirac occupations. Figure 08 is a diagnostic comparison of occupation kernels using the complete Hamiltonian; its alternative curve is not a physical current prediction. No claim is made that the supplied source script and revised workflow generate identical numerical outputs.

## Numerical outputs

The archive contains 40 annotated figures in PNG and PDF, CSV tables, a JSON summary and the test log. Analyses include matrix-element structure, hopping magnitudes, finite-device spectrum, density of states, transmission and bias-window zoom, current versus temperature, occupation-function comparison, quadrature sensitivity, resonance widths, inverse participation ratio and three local density-of-states profiles indexed by orbital. Atomic coordinates and twist angle are not inferred from the Hamiltonian alone; LDOS is therefore plotted against orbital index, not reconstructed positions.

## Figure catalogue

Every final figure includes a header identifying Si and InSb, the appropriate contact parameters or closed-device regime, and a precise methodological caption. Three added figures display the original contacted orbital indices, the two Fermi occupations and their temperature-dependent difference. These additional figures are derived from the supplied contact configuration, not from invented electrode band structures.

The extracted archive contains `FIGURES.md`, with all 40 captions and direct PNG/PDF links.

| Figure | Analysis |
|---|---|
| 01 | Hamiltonian |
| 02 | Hopping |
| 03 | Spectrum |
| 04 | Dos |
| 05 | Transmission |
| 06 | Bias window |
| 07 | Current temperature |
| 08 | Fermi comparison |
| 09 | Quadrature |
| 10 | Resonance widths |
| 11 | Ipr |
| 12 | Ldos |
| 13 | Ldos |
| 14 | Ldos |
| 15 | Current temperature extended |
| 16 | Current low regulator |
| 17 | Thermal current slope |
| 18 | Regulator convergence |
| 19 | Near coherent difference |
| 20 | Current voltage |
| 21 | Bias temperature map |
| 22 | Differential conductance |
| 23 | Conductance map |
| 24 | Linear conductance |
| 25 | Seebeck |
| 26 | Thermal conductance |
| 27 | Power factor |
| 28 | Spectral current |
| 29 | Cumulative current |
| 30 | Contact temperature |
| 31 | Contact coupling |
| 32 | Eigenchannels |
| 33 | Contact state overlap |
| 34 | Contact weight correlation |
| 35 | Closed ldos map |
| 36 | Peak open LDOS |
| 37 | Original Si/InSb contact orbital support |
| 38 | Si and InSb reservoir Fermi occupations at 300 K |
| 39 | Thermal broadening of the transport window |
| 40 | Energy-grid sensitivity of the transmission |

## Reproduction

Download and extract the archive. From the extracted `twisted-bilayer-graphene` directory:

```bash
python -m pip install -r requirements.txt
python run_all.py
python extended.py
python publication_figures.py
python -m unittest discover -s tests -v
```

`transport.py` implements the Hamiltonian reader and Green-function solver. `run_all.py` regenerates the baseline figures; `extended.py` reproduces the extended parameter sweeps and analyses. Both scripts regenerate the raw plots in `figures_raw/`. `publication_figures.py` preserves their PDF vectors and adds scientific metadata, creates figures 37–40 and refreshes figure 16 from archived numerical data, and exports the final figures and gallery. It can also be run directly on the archived raw figures without rerunning transport. The data tables, raw figures, and test log are supplied so that the results can be inspected without repeating the full parameter sweeps.

## Repository layout

```text
twisted-bilayer-graphene/
  README.md                 Scientific documentation
  CITATION.cff              Software citation metadata
  FIGURES.md                Figure catalogue with individual links
  transport.py              Hamiltonian loader and contact-projected NEGF
  run_all.py                Baseline numerical calculations
  extended.py               Extended transport and thermoelectric analysis
  publication_figures.py    Annotated plots and sampling diagnostic
  data/                     Supplied Hamiltonian, tables and summaries
  figures/                  40 annotated PNG/PDF pairs
  figures_raw/              Source plot PDFs
  docs/                     Three gallery sheets
  tests/                    Numerical and data consistency checks
  original/                 Unchanged source code (provenance)
  SHA256SUMS.txt             Integrity manifest
```

## References

- S. Datta, *Electronic Transport in Mesoscopic Systems*, Cambridge University Press (1995).
- C. Caroli et al., *Journal of Physics C: Solid State Physics* **4**, 916 (1971).

Before public redistribution, confirm that you have permission to publish the supplied Hamiltonian matrix. No open-source licence has been selected on the author's behalf.
