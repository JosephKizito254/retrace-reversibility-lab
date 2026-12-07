# RETRACE: Reversibility & Traceback Analytics

An interactive physics and data-analysis toolkit that runs entirely in the browser. No installs, no libraries, no network calls.

**Live demo:** https://josephkizito254.github.io/retrace-reversibility-lab/

> RETRACE does **not** reverse time and claims no new physics. It measures *how* and *why* time reversal fails, and turns that into practical analysis tools.

## What it does

| Tab | Idea | Real-world use |
|---|---|---|
| **Reversal** | A gas spreads out, every velocity is flipped, and the system tries to retrace its path. A noise control shows how fast reversal breaks. | Teaching entropy and Loschmidt's paradox; measuring sensitivity to error |
| **Source finder** | Sensors record arrival times of a hidden event. Running them backward locates the source. | Leak, fault, gunshot, earthquake and acoustic-event location |
| **Forecast horizon** | Two copies of a system differ by a tiny amount. The growth of their separation gives the Lyapunov exponent. | How far ahead a forecast can be trusted |
| **Validate** | Six built-in tests with a fixed random seed. | Reproducibility and trust |

## Method (short)

- 2D soft-sphere gas, velocity Verlet integration (time-reversible), soft walls, seeded random numbers.
- Entropy: 8x8 coarse-grained Shannon entropy, normalized to 1.
- Source finder: least-squares time-of-arrival (variance of residuals removes the unknown emission time), grid search plus local refinement.
- Forecast horizon: two-trajectory Lyapunov estimate, horizon = ln(1e6) / lambda.

## Measured results

From a headless run of the same code (5 runs for reversal, 200 trials for traceback, 8 runs for lambda). Units are arbitrary simulation units.

**Reversal (return error as % of box width)**

| Relative noise | Error |
|---|---|
| 0 to 1e-9 | below 0.005 |
| 1e-6 | 0.43 |
| 1e-4 | 4.4 |
| 1e-2 | 11.2 |

**Source finder (box = 300, 8 sensors)**

| Timing noise | Mean error |
|---|---|
| 0 | 0.00 |
| 1 | 0.68 |
| 3 | 2.00 |
| 8 | 5.30 |

Error growth rate: about 0.35 per time unit (range 0.31 to 0.40). This depends on density and parameters.

## Limitations

- Toy 2D model, not a model of any specific real system.
- Validation tests are consistency checks against known laws, not experiments on measured data.
- Source finder assumes straight-line travel at constant speed and known sensor positions.
- Not peer reviewed; no independent replication yet.

## Related work

Similar educational demos and specialist tools exist (reversal applets, acoustic time-reversal software, TISEAN, DynamicalSystems.jl). RETRACE's contribution is putting these ideas together in one small, reproducible, phone-friendly page.

## Run locally

Open `index.html` in any modern browser.

## Roadmap

- CSV upload of real sensor data for source finding
- Time-series irreversibility score
- Event-driven hard-sphere dynamics
- Independent replication

## Author

Joseph Omollo Kizito, Kenya. Frontend developer moving into data analytics.

## License

MIT
