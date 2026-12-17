# Nouman Sameer

MSc Data Science (University of Exeter) · Electrical Engineering graduate · Energy data and forecasting

I build and test forecasting, machine-learning and optimisation tools for energy data. My MSc finishes in January 2027 (dissertation submitted December 2026), and I am looking for a graduate or junior role in energy data analysis and forecasting in the UK.

[LinkedIn](https://www.linkedin.com/in/nouman-sameer) · [All repositories](https://github.com/noumansameer789?tab=repositories)

## Selected projects

| Project | Result, evidence and limits |
| --- | --- |
| [GridFlex GB](https://github.com/noumansameer789/uk-grid-flexibility-ml-platform)<br>Carbon forecasting and EV-charging scheduler | **31% lower carbon intensity than charging immediately, across 168 simulated back-tests (better in 88% of scenarios).** A FastAPI service forecasts GB grid carbon intensity 48 half-hours ahead from NESO data and schedules charging within power, energy and deadline limits. Walk-forward tested on 9,792 readings. A LightGBM challenger failed a fixed promotion gate on 960 later readings and was kept out of the service. Deployed to Azure Container Apps with Terraform on 24 November 2026, checked against ten gates, then removed to control cost; reported in a 3-page Power BI dashboard. Independent, AI-assisted project. Results are simulations, not measured charging. |
| [Solar battery controller](https://github.com/noumansameer789/solar-battery-ml-controller)<br>BS final-year project, team lead of three | **Solar irradiance forecast with R² 0.97 (MAE 32.4 Wh/m², chronological hold-out) and a sunny/not-sunny charging decision that was 96.4% accurate.** XGBoost trained on 22,943 cleaned NASA POWER records, run on a Raspberry Pi driving an ESP32 battery management system for a 259.7 Wh lithium-ion pack (nominal), with state-of-charge and state-of-health estimation, dual current sensing and a thermal cut-off. Figures are those of the 2025 project report and are not rerun here; the repository holds a tested control-policy example and links to the original firmware, report and photographs. |
| MSc dissertation<br>Machine-learned GNSS signal weighting | **18% lower smartphone positioning error at the median (3.22 m to 2.63 m) and at the 95th percentile (10.93 m to 8.93 m) on six locked test drives, evaluated once.** LightGBM predicts a weight for each satellite signal in a weighted-least-squares position solver, using 130,756 position fixes from 29 Google Smartphone Decimeter Challenge drives. Checked with leave-one-drive-out validation, bootstrap intervals, six robustness re-runs and a shuffled-label test. The cost, 2.5% of fixes lost against a pre-set limit, is reported as a negative result. AI-assisted code. Submitted December 2026; the report and code are not public while the work is assessed. |
| [UK open government data](https://github.com/noumansameer789/uk-open-data-analytics)<br>Individual MSc project | **Diagnosed a singular mixed-effects fit and so did not publish a league table of 346 local authorities; classified housing age from 66,987 Energy Performance Certificates with 74% held-out accuracy.** EPC and STATS19 analysis with PostgreSQL, Quarto, 25 tests and GitHub Actions. The public repository is a reconstruction with selected diagnostics and tests, not the full assessed pipeline. |

## More work

- [UK retrofit RAG assistant](https://github.com/noumansameer789/uk-retrofit-rag-assistant): citation-first answers over official UK home-energy guidance (FastAPI, local Ollama model). A local model passed all 64 authored regression cases; this is development evidence, not a production accuracy estimate. AI-assisted.
- [ECG heartbeat classification](https://github.com/noumansameer789/ecg-heartbeat-1d-cnn): 1D CNN on 109,446 beats with 94.9% held-out accuracy and 0.80 macro-F1 (coursework result; the repository holds the evaluation helpers, not the trained model).
- [SQL database design and query tuning](https://github.com/noumansameer789/agri-sustainability-database): a 23-field flat file normalised to an eight-table MySQL design; a covering index halved the rows examined (about 654,000 to 327,000) in a 650,000-row load test.
- [Heart-rate variability analysis](https://github.com/noumansameer789/hrv-analysis): correcting how beat intervals were filtered changed the age comparison across 20 recordings (RMSSD, p = 0.023); exploratory coursework.
- [Housing regression](https://github.com/noumansameer789/housing-regression-clustering) · [Network analysis](https://github.com/noumansameer789/weighted-network-fragility) · [Algorithms benchmarks](https://github.com/noumansameer789/algorithms-benchmark-suite) · [Board-game engine](https://github.com/noumansameer789/python-board-game-engine)
- [Engineering studies](engineering-studies): smaller MATLAB (engine-sound features for fault detection), PID control, networking and AI-governance examples, with explicit evidence limits.

## Tools and provenance

Python (pandas, NumPy, scikit-learn, XGBoost, LightGBM, PyTorch, TensorFlow/Keras), SQL (MySQL, PostgreSQL), MATLAB, FastAPI, Docker, MLflow, pytest, GitHub Actions, Azure Container Apps (Terraform), Raspberry Pi and ESP32.

Academic metrics are distinguished from reproducible portfolio tests in each README. AI-assisted implementation is disclosed; commit dates record publication and maintenance rather than the dates of the original coursework. No commit history has been backdated.
