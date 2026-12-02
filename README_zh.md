<br />
<p align="center">
  <a href="https://sites.utexas.edu/gisense/">
    <img src="./assets/GISenseLabLogo.jpg" alt="GISense Lab" width="200">
  </a>
</p>

<h1 align="center">基于数据驱动的分区 V2SFCA 扩展方法测度空间可达性</h1>

<p align="center">
  Measuring Spatial Accessibility by a Data-Driven, Area-Specific Extension of V2SFCA
</p>

<p align="center">
  <a href="https://doi.org/10.1016/j.healthplace.2026.103608"><img src="https://img.shields.io/badge/Paper-Health%20%26%20Place-1f6feb" alt="Paper"></a>
  <a href="https://doi.org/10.1016/j.healthplace.2026.103608"><img src="https://img.shields.io/badge/DOI-10.1016%2Fj.healthplace.2026.103608-f0883e" alt="DOI"></a>
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2da44e" alt="MIT License"></a>
</p>

<p align="center">
  <a href="./README.md">English</a> | <b>简体中文</b>
</p>

<p align="center">
  <img src="./assets/travel_burden.png" alt="城市与乡村居民对出行负担的反应不同" width="820">
</p>

## 📚 目录

* [引用](#-引用)
* [项目简介](#-项目简介)
* [代码使用](#-代码使用)
* [文件结构](#-文件结构)
* [联系方式](#-联系方式)

<!-- Citation -->
## 📖 引用

如果你在研究或应用中使用了本代码，请引用：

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
## 🌟 项目简介

空间可达性指人们获得某项服务的难易程度，它既取决于有多少供给，也取决于人们愿意为此出行多远。常用的测度方法，例如广义两步移动搜索法（G2SFCA），通常假设所有人使用同一个距离衰减函数和同一个搜寻半径。但现实中，不同类型地区的出行行为差别很大：与都市区居民相比，城市化程度较低地区的居民对长距离出行的容忍度可能更高。

<p align="center">
  <img src="./assets/area_specific_catchments.png" alt="城市与乡村地区的搜寻范围和距离衰减不同" width="720">
</p>

本仓库实现的是一种**数据驱动、分地区类型（area-specific）的可变搜寻半径两步移动搜索法（V2SFCA）**。距离衰减函数和搜寻阈值由观测到的出行流量通过重力模型标定，并且对每种地区类型分别标定（论文中为都市区 metropolitan、小都市区 micropolitan、小城镇 small town 和乡村 rural 四类）。随后用这些分区参数计算可达性。

方法的三个要点：

* **每种地区类型有各自的衰减曲线。** 函数形式、摩擦系数 `beta` 和搜寻阈值 `d0` 都因地区类型而异。
* **衰减从最近的设施开始。** 在达到该地区类型的最小出行成本 `d_min` 之前不会发生衰减，因此曲线开头是一段权重为 1 的平台。
* **两步计算，同一个权重。** 每个"需求单元—设施"组合的权重由*需求单元*所属地区类型的曲线决定，并且两步使用同一个权重。这样可以保持供需平衡：需求加权的平均可达性等于总供给除以总需求。

该方法在 Li et al. (2026) 中提出，并用于测度佛罗里达州产科医院的可达性：

<p align="center">
  <img src="./assets/florida_accessibility.png" alt="用数据驱动的 V2SFCA 估计的佛罗里达州县级可达性" width="560">
  <br>
  <sub>图片来自 Li et al. (2026)。</sub>
</p>

> **关于本仓库中的数据。** 论文使用的出生记录属于保密数据，无法公开。因此本仓库提供的是一份**合成**的示例数据，其中的需求单元和设施只是抽象编码。代码用通用的供给与需求术语编写，可以用于任何具备需求量、供给容量和出行成本数据的服务。

## 💻 代码使用

### 环境

1. Python 3.9 或更高版本，以及 Jupyter（JupyterLab、Jupyter Notebook 或 VS Code）

2. 安装依赖

```bash
git clone https://github.com/GISense/V2SFCA_Maternal_FL.git
cd V2SFCA_Maternal_FL
pip install -r requirements.txt   # numpy、pandas、matplotlib
```

### 运行 Notebook

打开 [area_specific_v2sfca.ipynb](./area_specific_v2sfca.ipynb)，从头到尾运行。它依次完成：

1. 读入数据和参数；
2. 给每个"需求单元—设施"组合赋权重；
3. 计算每个设施的供需比（第一步）；
4. 计算每个需求单元的可达性（第二步）；
5. 检验供需平衡；
6. 汇总结果并保存到 `outputs/accessibility.csv`。

说明：notebook 中的说明文字和代码注释均为英文。

### 数据准备

在 `data` 文件夹中放入三张表：

| 文件 | 每行代表 | 列 |
|---|---|---|
| `demand.csv` | 一个需求单元 | `unit_id`、`demand`、`area_type` |
| `supply.csv` | 一个设施 | `facility_id`、`capacity` |
| `od.csv` | 一个"需求单元—设施"组合 | `unit_id`、`facility_id`、`travel_cost`、`flow` |

* `area_type` 是允许拥有各自出行行为的分组。
* `od.csv` 为每个"需求单元—设施"组合提供两类不同的信息：
  * `travel_cost` 是该组合的出行成本（单位不限，示例中为分钟）。这一列是**必需的**：可达性计算要用它给每个组合赋权重，因此表中必须包含**所有**组合。notebook 不计算出行成本。
  * `flow` 是从需求单元到设施的出行次数。距离衰减函数正是用这类观测流量拟合出来的，方法见论文。本仓库已经在 `parameters.csv` 中给出了衰减函数的形式及其参数，所以可达性计算**不使用** `flow`，这一列可以没有。

示例数据包含 300 个需求单元（都市区 180、小都市区 60、小城镇 30、乡村 30）、20 个设施，以及每个组合之间的出行成本。数据为模拟生成，没有现实含义。

### 参数

[parameters.csv](./parameters.csv) 中每种地区类型占一行。不同的地区类型可以使用不同的衰减函数。

| 列 | 含义 |
|---|---|
| `area_type` | 地区类型的名称，与 `demand.csv` 中的写法一致 |
| `function` | 距离衰减函数的名称 |
| `beta` | 该函数的摩擦系数 |
| `d_min` | 最小出行成本：不超过该值时权重为 1 |
| `d0` | 搜寻阈值：超过该值时权重为 0 |

```
area_type,function,beta,d_min,d0
Metropolitan,lognormal,0.1965,1.92,95.18
Micropolitan,normal,0.0008,6.20,173.83
Small Town,normal,0.0017,11.52,164.25
Rural,lognormal,0.1962,19.85,141.61
```

文件中提供的数值是论文针对佛罗里达州报告的实证估计，出行时间以分钟计。请根据你自己的研究替换成合适的数值。

### 距离衰减函数

记调整后的出行成本为 `x = travel_cost - d_min`：

| 名称 | 公式 |
|---|---|
| `power` | `f(x) = (x + 1)^(-beta)` |
| `exponential` | `f(x) = exp(-beta * x)` |
| `sqrt_exponential` | `f(x) = exp(-beta * sqrt(x))` |
| `normal` | `f(x) = exp(-beta * x^2)` |
| `lognormal` | `f(x) = exp(-beta * ln(x + 1)^2)` |

一个组合的权重：当 `travel_cost <= d_min` 时为 1，在 `d_min` 与 `d0` 之间按 `f` 计算，当 `travel_cost > d0` 时为 0。

<p align="center">
  <img src="./assets/decay_curves.png" alt="各地区类型的实证距离衰减曲线" width="760">
  <br>
  <sub><b>各地区类型的实证距离衰减曲线。</b>距离衰减只在到达最近的设施之后才开始发生。</sub>
</p>

这五种备选形式参考自 Wang and Liu (2023)，此处以调整后的出行成本表示：

> Wang, F., & Liu, L. (2023). *Computational Methods and GIS Applications in Social Science* (3rd ed.). CRC Press. https://doi.org/10.1201/9781003292302

### 使用自定义衰减函数

其他任何函数形式都可以在 notebook 的第 2 节用一行代码加入，然后在 `parameters.csv` 中按名称使用：

```python
DECAY_FUNCTIONS["my_logistic"] = lambda x, beta: 1.0 / (1.0 + beta * x ** 1.5)
```

函数接收调整后的出行成本 `x`（NumPy 数组，`x >= 0`）和系数 `beta`，返回 0 到 1 之间的权重，并且在 `x = 0` 时等于 1。

### 使用你自己的数据

1. 用你自己的表替换 `data` 中的三个文件，保持列名不变。
2. 修改 `parameters.csv`：你的 `demand.csv` 中出现的每种地区类型各占一行。
3. 从头到尾运行 notebook。

## 📁 文件结构

```
V2SFCA_Maternal_FL
|-- area_specific_v2sfca.ipynb    # 分析流程，逐步讲解
|-- parameters.csv                # 每种地区类型的衰减函数与阈值
|-- data
|   |-- demand.csv                # 需求单元
|   |-- supply.csv                # 设施
|   |-- od.csv                    # 每个需求单元到每个设施的出行成本
|-- outputs
|   |-- accessibility.csv         # notebook 输出的结果
|-- assets                        # 本页面使用的图片
|-- requirements.txt
|-- CITATION.cff
|-- LICENSE
```

## 📫 联系方式

如有问题、反馈或合作意向，欢迎联系：

- Hanqi Li：[lihanqi1010@outlook.com](mailto:lihanqi1010@outlook.com)
- Yuhao Kang：[yuhao.kang@austin.utexas.edu](mailto:yuhao.kang@austin.utexas.edu)
