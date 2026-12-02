<br />
<p align="center">
  <a href="https://sites.utexas.edu/gisense/">
    <img src="./assets/GISenseLabLogo.jpg" alt="GISense Lab" width="200">
  </a>
</p>

<h1 align="center">Measuring Spatial Accessibility by a Data-Driven, Area-Specific Extension of V2SFCA</h1>

<p align="center">
  <a href="https://doi.org/10.1016/j.healthplace.2026.103608"><img src="https://img.shields.io/badge/Paper-Health%20%26%20Place-1f6feb" alt="Paper"></a>
  <a href="https://doi.org/10.1016/j.healthplace.2026.103608"><img src="https://img.shields.io/badge/DOI-10.1016%2Fj.healthplace.2026.103608-f0883e" alt="DOI"></a>
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2da44e" alt="MIT License"></a>
</p>

<p align="center">
  <b>English</b> | <a href="./README_zh.md">简体中文</a>
</p>

<p align="center">
  <img src="./assets/travel_burden.png" alt="Response to travel burden differs between urban and rural residents" width="820">
</p>

## 📚 Table of Contents

* [Citation](#-citation)
* [About the Project](#-about-the-project)
* [Code Usage](#-code-usage)
* [Folder Structure](#-folder-structure)
* [Contact](#-contact)

<!-- Citation -->
## 📖 Citation

If you use this code in your research or applications, please cite:

Li, H., Wang, F., Zhang, R., Qin, A., Javan, E., Reddy, R., Harper, L., Hung, P., & Kang, Y. (2026). Measuring maternal healthcare accessibility in Florida by a data-driven extension of V2SFCA. *Health & Place*, 98, 103608. https://doi.org/10.1016/j.healthplace.2026.103608

```
@article{LI2026103608,
title = {Measuring maternal healthcare accessibility in Florida by a data-driven extension of V2SFCA},
journal = {Health \& Place},
volume = {98},
pages = {103608},
year = {2026},
issn = {1353-8292},
doi = {https://doi.org/10.1016/j.healthplace.2026.103608},
author = {Hanqi Li and Fahui Wang and Ran Zhang and Andy Qin and Emily Javan and Rajesh Reddy and Lorie Harper and Peiyin Hung and Yuhao Kang},
keywords = {Maternal healthcare, Accessibility, Variable catchment 2SFCA (V2SFCA), Patient flow data, Area-specific modeling, Rural healthcare},
}
```

<!-- ABOUT THE PROJECT -->
## 🌟 About the Project

Spatial accessibility, the ease with which people can reach a service, depends on how much supply is available and on how far people are willing to travel for it. Widely used measures, such as the Generalized Two-Step Floating Catchment Area method (G2SFCA), usually assume one distance decay function and one catchment size for everybody. In reality, people in different kinds of places travel very differently: residents of less urbanised areas may have a higher tolerance for long trips than residents of metropolitan areas.

<p align="center">
  <img src="./assets/area_specific_catchments.png" alt="Catchments and distance decay differ between urban and rural areas" width="720">
</p>

This repository implements a **data-driven, area-specific Variable-catchment 2SFCA (V2SFCA)**. Distance decay functions and catchment thresholds are calibrated from observed travel flows with gravity models, separately for each area type (metropolitan, micropolitan, small town and rural in the paper). Accessibility is then computed with these area-specific parameters.

Three ideas define the method:

* **Each area type has its own decay curve.** The function, its friction coefficient `beta` and the catchment threshold `d0` differ between area types.
* **Decay starts at the nearest facility.** No decay can occur before the minimum travel cost `d_min` of an area type is reached, so the curve begins with a platform of weight 1.
* **One weight, two steps.** Every demand unit–facility pair is weighted by the curve of the area type of the *demand unit*, and the same weight is used in both steps. This preserves the supply–demand balance: the demand-weighted mean accessibility equals total supply divided by total demand.

The method was developed and applied in Li et al. (2026) to measure accessibility to obstetric hospitals in Florida:

<p align="center">
  <img src="./assets/florida_accessibility.png" alt="County-level accessibility in Florida estimated with the data-driven V2SFCA" width="560">
  <br>
  <sub>Figure from Li et al. (2026).</sub>
</p>

> **About the data in this repository.** The birth records used in the paper are confidential and cannot be shared. This repository therefore ships a **synthetic** example dataset in which demand units and facilities are abstract codes. The code is written in general supply–demand terms, so it can be applied to any service for which demand, capacity and travel cost are available.

## 💻 Code Usage

### Environment

1. Python 3.9 or newer, with Jupyter (JupyterLab, Jupyter Notebook or VS Code)

2. Install dependencies

```bash
git clone https://github.com/GISense/V2SFCA_Maternal_FL.git
cd V2SFCA_Maternal_FL
pip install -r requirements.txt   # numpy, pandas, matplotlib
```

### Run the Notebook

Open [area_specific_v2sfca.ipynb](./area_specific_v2sfca.ipynb) and run it from top to bottom. It

1. loads the data and the parameters,
2. gives every demand unit–facility pair a weight,
3. computes the supply-to-demand ratio of each facility (step 1),
4. computes the accessibility of each demand unit (step 2),
5. checks the supply–demand balance, and
6. summarises the results and saves them to `outputs/accessibility.csv`.

### Data Management

Place three tables in the `data` folder:

| File | One row per | Columns |
|---|---|---|
| `demand.csv` | demand unit | `unit_id`, `demand`, `area_type` |
| `supply.csv` | facility | `facility_id`, `capacity` |
| `od.csv` | demand unit–facility pair | `unit_id`, `facility_id`, `travel_cost`, `flow` |

* `area_type` is the group that is allowed to have its own travel behaviour.
* `od.csv` holds two different kinds of information for every demand unit–facility pair:
  * `travel_cost` is the travel cost of the pair (any unit; minutes in the example). It is **required**: the accessibility calculation uses it to weight every pair, so the table must list **every** pair. The notebook does not compute travel costs.
  * `flow` is the number of trips from the demand unit to the facility. Observed flows of this kind are what the distance decay functions are fitted to, as described in the paper. In this repository the decay functions and their parameters are already provided in `parameters.csv`, so `flow` is **not used** by the accessibility calculation and the column can be left out.

The example dataset contains 300 demand units (180 metropolitan, 60 micropolitan, 30 small town, 30 rural), 20 facilities and the travel cost between every pair. It is simulated and carries no real-world meaning.

### Parameters

[parameters.csv](./parameters.csv) holds one row per area type. Different area types may use different decay functions.

| Column | Meaning |
|---|---|
| `area_type` | name of the area type, as written in `demand.csv` |
| `function` | name of the distance decay function |
| `beta` | friction coefficient of that function |
| `d_min` | minimum travel cost: the weight is 1 up to this value |
| `d0` | catchment threshold: the weight is 0 beyond this value |

```
area_type,function,beta,d_min,d0
Metropolitan,lognormal,0.1965,1.92,95.18
Micropolitan,normal,0.0008,6.20,173.83
Small Town,normal,0.0017,11.52,164.25
Rural,lognormal,0.1962,19.85,141.61
```

The values provided are the empirical estimates reported in the paper for Florida, with travel time in minutes. Replace them with values suited to your own study.

### Distance Decay Functions

With the adjusted travel cost `x = travel_cost - d_min`:

| Name | Formula |
|---|---|
| `power` | `f(x) = (x + 1)^(-beta)` |
| `exponential` | `f(x) = exp(-beta * x)` |
| `sqrt_exponential` | `f(x) = exp(-beta * sqrt(x))` |
| `normal` | `f(x) = exp(-beta * x^2)` |
| `lognormal` | `f(x) = exp(-beta * ln(x + 1)^2)` |

The weight of a pair is 1 when `travel_cost <= d_min`, follows `f` between `d_min` and `d0`, and is 0 when `travel_cost > d0`.

<p align="center">
  <img src="./assets/decay_curves.png" alt="Empirical distance decay curves by area type" width="760">
  <br>
  <sub><b>Empirical distance decay curves by area type.</b> Distance decay occurs only after the nearest facility has been reached.</sub>
</p>

The five candidate forms follow Wang and Liu (2023), written here in terms of the adjusted travel cost:

> Wang, F., & Liu, L. (2023). *Computational Methods and GIS Applications in Social Science* (3rd ed.). CRC Press. https://doi.org/10.1201/9781003292302

### Use Your Own Decay Function

Any other form can be added in section 2 of the notebook with one line, and then used by name in `parameters.csv`:

```python
DECAY_FUNCTIONS["my_logistic"] = lambda x, beta: 1.0 / (1.0 + beta * x ** 1.5)
```

The function receives the adjusted travel cost `x` (a NumPy array, `x >= 0`) and the coefficient `beta`, and must return weights between 0 and 1, with 1 at `x = 0`.

### Use Your Own Data

1. Replace the three files in `data` with your own tables, keeping the column names.
2. Edit `parameters.csv`: one row per area type found in your `demand.csv`.
3. Run the notebook from top to bottom.

## 📁 Folder Structure

```
V2SFCA_Maternal_FL
|-- area_specific_v2sfca.ipynb    # the analysis, step by step
|-- parameters.csv                # decay function and thresholds of each area type
|-- data
|   |-- demand.csv                # demand units
|   |-- supply.csv                # facilities
|   |-- od.csv                    # travel cost between every demand unit and facility
|-- outputs
|   |-- accessibility.csv         # result written by the notebook
|-- assets                        # images used in this page
|-- requirements.txt
|-- CITATION.cff
|-- LICENSE
```

## 📫 Contact

For questions, feedback, or collaboration inquiries, feel free to contact:

- Hanqi Li: [lihanqi1010@outlook.com](mailto:lihanqi1010@outlook.com)
- Yuhao Kang: [yuhao.kang@austin.utexas.edu](mailto:yuhao.kang@austin.utexas.edu)
