# STA1 — Statistics and Data Analysis for Engineers

VIA University College · 2026

This repository contains six group assignments and a [group project on building energy use](./Group_Project/Group_project.ipynb). Each Jupyter notebook combines Python calculations and plots with an explanation of what the results mean for an engineering decision.

## Assignments

| Notebook | Engineering question | Statistical methods |
| --- | --- | --- |
| [1. Data and probability](./Assignment1/Assignment1.ipynb) | How do service latencies and building conditions vary, and how reliable are alerts? | Grouped summaries, histograms, boxplots, the IQR rule, conditional probability and Bayes’ theorem |
| [2. Probability models](./Assignment2/Assignment2.ipynb) | How can we model cooling-unit failures, event counts, concrete strength and repair times? | Finite probability distributions, binomial and Poisson counts, uniform, normal and exponential models, and graphical checks of fit |
| [3. Sampling and estimation](./Assignment3/Assignment3.ipynb) | How precisely can we estimate mean sensor error and the proportion of legitimate logins rejected? | Sampling simulations, the central limit theorem, t and bootstrap intervals, Wilson and Wald intervals, and sample-size planning |
| [4. One- and two-sample tests](./Assignment4/Assignment4.ipynb) | Do sensors and login systems meet their targets? How do coatings, energy use and software failure rates compare? | One-sample, Welch’s and paired t-tests, an exact binomial test, a two-proportion z-test and a risk-difference interval |
| [5. ANOVA and linear regression](./Assignment5/Assignment5.ipynb) | Does composite strength differ by curing method? How well does flow rate predict pump energy use? | Classical and Welch’s ANOVA, Tukey HSD, eta squared, simple linear regression, influence diagnostics, and confidence and prediction intervals |
| [6. Categorical data](./Assignment6/Assignment6.ipynb) | Does the safety-event mix match historical proportions, and does it differ across sites? | Chi-square goodness-of-fit and homogeneity tests, residuals, Cramér’s V, a permutation check and Fisher’s exact test for a sparse 2 × 2 table |

## Assignment findings and datasets

The first two assignments describe observations and build probability models. Assignments 3 and 4 use samples to estimate population quantities and test engineering targets. The final two assignments extend those comparisons to several groups, continuous predictors and categorical outcomes.

### 1. Data and probability — What makes an alert useful?

**Data:** [Digital services](./data/assignment01_digital_services.csv) (144 records) and [smart building](./data/assignment01_smart_building.csv) (96 hourly zone records).

The identity service had the shortest response times and orders the longest. All three services had right-skewed latency distributions. The boxplots flagged unusually slow responses, but the analysis retained them because a long delay can be a genuine service event. In the building data, the south zone was about 1 °C warmer, while the north zone used more energy on average.

The separate alert scenario illustrates why a high detection rate can be misleading. Under the assumed probabilities, the detector caught 97% of malicious attempts, yet only **28% of alerts** indicated a malicious attempt. Legitimate attempts were so common that even a small false-positive rate generated many alerts. Lowering that rate raised the probability of a malicious attempt given an alert to **54%**.

### 2. Probability models — How closely do predictions match observations?

**Data:** [Concrete strength](./data/assignment02_concrete_strength.csv) (160 measurements) and [service repairs](./data/assignment02_service_repairs.csv) (180 records).

The notebook starts with a probability table for cooling-unit failures. It then distinguishes a count of successes in a fixed number of trials (binomial) from a count of events over time (Poisson). For example, extending an observation period from 8 to 24 hours triples the expected count under a constant rate. The event probability must then be recalculated.

For continuous measurements, the notebook compares fitted models with histograms, Q–Q plots and observed proportions. The normal model described concrete strength well. The exponential model was a reasonable approximation for restoration times, but it slightly underestimated the proportion of outages lasting **two to three hours**.

### 3. Sampling and estimation — How precise are the estimates?

**Data:** [Sensor calibration](./data/assignment03_sensor_calibration.csv) (64 observations) and [access control](./data/assignment03_access_control.csv) (240 staged login attempts).

Simulations distinguish two ideas: the law of large numbers describes how a growing sample’s average settles near the population mean, while the central limit theorem describes the distribution of averages across repeated samples.

| Population quantity | Estimate | 95% confidence interval | Method |
| --- | ---: | ---: | --- |
| Mean sensor calibration error | 0.188 °C | 0.032 to 0.345 °C | Student’s t, checked by bootstrap |
| Probability of rejecting a legitimate login | 8.3% | 5.5% to 12.5% | Wilson, compared with Wald |

The sample-size calculations show how much data a desired margin of error requires. More staged attempts can improve precision, but they cannot establish whether the test conditions represent everyday users and devices.

### 4. Hypothesis testing — Is an improvement large enough to matter?

**Data:** The two datasets from Assignment 3, plus [coating durability](./data/assignment04_coating_durability.csv) (92 specimens) and [energy retrofit](./data/assignment04_energy_retrofit.csv) (36 buildings). The software comparison uses failure counts supplied directly in the notebook.

The one-sample tests compare mean sensor error with zero and the false-rejection probability with a 5% target. The remaining comparisons show why the choice of test depends on how observations were collected:

| Comparison | Design and result | Engineering interpretation |
| --- | --- | --- |
| Modified vs standard coating | Independent specimens; estimated gain of 15.20 hours (95% CI: 7.27 to 23.13) | The interval excludes zero but includes gains below the 8-hour target. |
| Energy before vs after retrofit | Paired measurements; mean reduction of 4.82 kWh/day | Each building serves as its own baseline. The group project examines whether this saving is sufficient. |
| Software A vs B | Independent requests; 38/300 failures for A and 22/320 for B | B’s observed failure rate was 5.79 percentage points lower (95% CI for A minus B: 1.12 to 10.47 points). |

### 5. ANOVA and regression — Comparing methods and predicting energy use

**Data:** [Composite strength](./data/assignment05_composite_strength.csv) (96 specimens) and [pump energy](./data/assignment05_pump_energy.csv) (55 runs).

For four curing methods, ANOVA tests whether all population means are equal. Tukey’s comparisons then identify which pairs differ. The strongest method averaged about **11.4 MPa more than ambient curing** (simultaneous 95% interval: 7.7 to 15.1 MPa). Unequal group spreads prompted a separate Welch ANOVA check of the overall result.

For the pump, each additional 1 L/min of flow corresponded to an estimated **0.41 kWh increase** in mean energy use. The fitted line explained about 92% of the observed variation. The notebook compares mean and individual predictions at 70 L/min and explains why predictions at 10 or 120 L/min would be unreliable: the tested range was approximately 23–97 L/min.

### 6. Categorical data — Has the safety-event mix changed?

**Data:** [Safety events](./data/assignment06_safety_events.csv) (270 events across three sites), plus a separate interlock trial table in the notebook.

The historical and site comparisons answer different questions. The overall event mix differed clearly from historical proportions (p = 0.00031), with **64 mechanical events versus 40.5 expected**. Evidence of differences between sites was weaker: the Pearson test (p = 0.0483) and a 5,000-shuffle permutation check (p = 0.0496) both fell just below 0.05.

In the smaller interlock study, unwanted trips occurred in 1 of 20 trials with the existing design and 7 of 20 with the modified design. Fisher’s exact test accommodates the sparse counts. The observed increase warrants further testing before adopting the modification.

## Group project: Should the energy retrofit be rolled out?

**Recommendation: run a controlled pilot before wider deployment.** The [project notebook](./Group_Project/Group_project.ipynb) reports an average reduction of **4.82 kWh/day** across 36 buildings. Both the paired t interval and the bootstrap interval support a positive mean saving, but neither establishes that the population mean meets the project’s planning threshold of **5 kWh/day**.

- [Retrofit measurements](./data/assignment04_energy_retrofit.csv): Energy use fell in 30 buildings and rose in 6. Only 17 of the 36 buildings saved at least 5 kWh/day. Without an untreated comparison group, the study cannot isolate the effect of the retrofit.
- [Smart-building measurements](./data/assignment01_smart_building.csv): Across 96 hourly zone records, the regression estimated 0.89 kWh lower hourly use per 1 °C higher outdoor temperature. The notebook compares the interval for mean use at 7 °C with the wider prediction interval for a single observation.

The two datasets describe different observational units, so the project analyses them separately. The temperature model shows why the pilot should track weather and occupancy; it cannot tell us how much of the observed saving was due to weather.

### How the project builds on the assignments

The project takes the paired comparison from Assignment 4, checks its uncertainty using the bootstrap approach from Assignment 3, and applies the regression methods from Assignment 5 to the building records first explored in Assignment 1.

| Analysis | Result | What it tells us |
| --- | --- | --- |
| Paired t-test of zero mean saving | t(35) = 6.43, p < 0.001; 95% CI: 3.30–6.35 kWh/day | Taking **before minus after** makes a positive difference a saving. The interval excludes zero but spans 5 kWh/day. |
| Percentile bootstrap | 20,000 resamples of building differences; 95% CI: 3.36–6.27 kWh/day | Resampling whole differences preserves the pairing. The conclusion about the target is unchanged. |
| Temperature regression at 7 °C | Predicted hourly use: 38.35 kWh; 95% CI for the mean: 37.88–38.82 kWh; 95% prediction interval: 33.75–42.95 kWh | A single future observation is harder to predict than the average because individual readings also vary around the fitted line. |

**What the pilot should measure:** Compare treated and untreated buildings over comparable periods, record weather and occupancy, and agree on a minimum worthwhile saving before analysis. The 5 kWh/day figure is a planning assumption, not a confirmed economic break-even point.

## Run the notebooks

From the repository root, use a Python 3 environment and run:

```bash
python -m pip install jupyterlab numpy pandas matplotlib scipy statsmodels
python -m jupyterlab
```

Open a notebook from the table or the group project link, select the same Python environment as the kernel, then choose **Restart Kernel and Run All Cells** to reproduce the analysis.

Keep the original CSV files in [data/](./data/) and perform transformations in the notebooks. The filename prefix identifies the assignment that introduced each dataset. Assignment 4 also reuses Assignment 3’s sensor and access-control data and defines the software failure counts directly in the notebook.

## Group members

| Name            | Student number |
| --------------- | -------------: |
| Bibek Chaudhary |         344326 |
| Samo Susa       |         343876 |
| Sneha Koirala   |         345788 |
| Tomas Psotka    |         343207 |

## AI use and academic responsibility

Each notebook includes an AI-use statement. The group project describes how ChatGPT and OpenAI Codex contributed to the text and code, which interpretations were corrected, and how the calculations were checked. Each group member is responsible for understanding and explaining the submitted work under VIA University College’s academic-integrity requirements.
