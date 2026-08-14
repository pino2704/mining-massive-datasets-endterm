
# Mining Massive Data Sets – Endterm Project

This repository contains the endterm project for the **Mining Massive Data Sets** course at **Ton Duc Thang University**.  
The project is organized into four main tasks:

1. Hierarchical clustering in a non-Euclidean space  
2. Gold price prediction using distributed Linear Regression  
3. Dimensionality reduction with the CUR algorithm  
4. Web page ranking with the PageRank algorithm  

---

## Table of Contents

- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Setup](#setup)
- [Tasks](#tasks)
  - [Task 1 – Non-Euclidean Hierarchical Clustering](#task-1--non-euclidean-hierarchical-clustering)
  - [Task 2 – Gold Price Prediction (Linear Regression)](#task-2--gold-price-prediction-linear-regression)
  - [Task 3 – CUR Dimensionality Reduction](#task-3--cur-dimensionality-reduction)
  - [Task 4 – PageRank on it.tdtu.edu.vn](#task-4--pagerank-on-ittdtueduvn)
- [Results (Summary)](#results-summary)
- [Report](#report)
- [Team](#team)
- [License](#license)

---

## Project Structure

```text
.
├── Source/
│   ├── Task01/
│   │   └── Task01.ipynb        # Hierarchical clustering on string shingles
│   ├── Task02/
│   │   ├── Task02.ipynb        # Gold price prediction with PySpark Linear Regression
│   │   └── gold_prices.csv     # Gold price dataset (2009–2025)
│   ├── Task03/
│   │   └── Task03.ipynb        # CUR dimensionality reduction
│   └── Task04/
│       └── Task04.ipynb        # PageRank and web crawling
└── Report/
│   └── report.pdf              # IEEE-style report for the project
│   └── report.zip              # LaTEX source
└── Question/
    └── 2425-HK2-MMDS-CK.pdf    # ENDTERM PROJECT TOPIC
    └── gold_prices.csv         # Data for Task 2, 3

```

---

## Requirements

Main technologies and libraries used:

* Python 3.11+
* PySpark
* NumPy
* Pandas
* Matplotlib
* Requests / HTTP client (for crawling)
* HTML parser (e.g., BeautifulSoup4)
* Any other utilities listed in the notebooks

You can install the core Python dependencies with:

```bash
pip install pyspark numpy pandas matplotlib requests beautifulsoup4
```

---

## Setup

1. **Clone the repository**

```bash
git clone https://github.com/pino2704/mining-massive-datasets-endterm.git
cd mining-massive-datasets-endterm
```

2. **Create and activate a virtual environment (optional but recommended)**

```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt   # if you create one
# or install manually as listed in the Requirements section
```

4. **Start Jupyter**

```bash
jupyter notebook
```

Then open the corresponding notebook in `Source/Task0X/`.

---

## Tasks

### Task 1 – Non-Euclidean Hierarchical Clustering

**Goal**

Perform hierarchical clustering on string data in a non-Euclidean space.

**Main ideas**

* Generate ~10,000 random alphabetical strings (length 32–64).
* Apply **4-shingle** tokenization to convert each string into a set of shingles.
* Use **Jaccard distance** between shingle sets as the distance metric.
* Implement **Agglomerative Clustering (bottom-up)** in the form of a class:

  * Each shingle set is treated as a point in a non-Euclidean space.
  * Cluster representatives are **clustroids** (points with minimum average distance to others in the cluster).
  * Cluster distance is defined as the distance between clustroids.
* Optimize merging using a **Priority Queue** that stores distances between cluster pairs.

**Notebook**

* `Source/Task01/Task01.ipynb`

The notebook also visualizes:

* Average distance from each sample to its clustroid for each cluster (bar chart).
* Number of samples per cluster.

---

### Task 2 – Gold Price Prediction (Linear Regression)

**Goal**

Forecast daily **buy** and **sell** gold prices in Vietnam using distributed Linear Regression.

**Dataset**

* `gold_prices.csv` – daily gold prices from **2009-08-01** to **2025-01-01**
* Columns: `Date`, `Buy Price`, `Sell Price`.

**Method**

* Load and preprocess data using **PySpark**.
* Build features for each date *t*:

  * **Features**: gold prices from the previous 10 days.
  * **Label**: price at day *t*.
* Randomly split the samples into **70% training** and **30% test** sets.
* Train two separate **Linear Regression** models (`pyspark.ml.regression.LinearRegression`):

  * One for **buy** price.
  * One for **sell** price.
* Evaluate using:

  * **RMSE** (Root Mean Square Error)
  * **MAE** (Mean Absolute Error)
* Plot:

  * Training loss curves.
  * Bar charts comparing metrics on train vs test.

**Notebook**

* `Source/Task02/Task02.ipynb`

---

### Task 3 – CUR Dimensionality Reduction

**Goal**

Reduce the dimensionality of the 10-dimensional feature vectors from Task 2 down to 5 dimensions using a distributed **CUR decomposition**.

**Method**

* Reuse the (features, label) pairs created in Task 2.
* Implement CUR in PySpark as a class:

  * Treat the feature column as a matrix ( A \in \mathbb{R}^{m \times n} ).
  * Approximate ( A \approx C U R ) where:

    * ( C ): selected important columns,
    * ( R ): selected important rows,
    * ( U ): small core matrix computed via SVD on an intersection submatrix.
* Use **RowMatrix** and **SVD** to compute a numerically stable pseudoinverse.
* Select rows/columns based on an importance score derived from squared values.
* Compute new **row embeddings** (reduced features) and train new Linear Regression models on the reduced data.
* Compare RMSE/MAE on:

  * Original 10-dimensional features.
  * CUR-reduced 5-dimensional features.

**Notebook**

* `Source/Task03/Task03.ipynb`

---

### Task 4 – PageRank on it.tdtu.edu.vn

**Goal**

Rank web pages in the `https://it.tdtu.edu.vn` domain using a distributed implementation of the **PageRank** algorithm.

**Web crawling**

* Start from the root page `https://it.tdtu.edu.vn`.
* Crawl only pages within the same domain.
* Exclude static resources (images, CSS, JS, videos, etc.).
* Store the graph as an **edge list** of `<source URL, destination URL>` pairs in a PySpark DataFrame.
* Use **Breadth-First Search (BFS)** with:

  * Parallel processing and multi-threading to accelerate crawling.
  * Options to limit BFS depth (e.g., 2–3 levels) for efficiency.

**PageRank**

* Implement PageRank in PySpark as a reusable class:

  * Initialize equal scores for all pages.
  * Iteratively update scores based on inbound links and a damping factor.
  * Handle dead ends and spider traps via random jumps.
* Compare ranking results for different crawl depths and numbers of iterations.

**Notebook**

* `Source/Task04/Task04.ipynb`

---

## Results (Summary)

* **Task 1:**
  The agglomerative clustering algorithm successfully grouped 10,000 shingle-based string representations.
  Average Jaccard distances to clustroids are high due to randomly generated strings, but the implementation scales well thanks to priority-queue optimization.

* **Task 2:**
  Linear Regression models for buy and sell prices achieve **low RMSE and MAE**, with the sell-price model slightly outperforming the buy-price model.
  The models are suitable as decision-support tools for short-term gold price forecasting.

* **Task 3:**
  The CUR-reduced 5-dimensional features yield performance close to the original 10-dimensional features.
  Training on the reduced data is faster, showing that CUR provides a good trade-off between accuracy and efficiency.

* **Task 4:**
  PageRank on the crawled sub-pages identifies the most important pages in the IT faculty website.
  A moderate BFS depth and a reasonable number of PageRank iterations are sufficient to stabilize the top rankings.

(For detailed figures, tables, and numerical metrics, see `Report/report.pdf`.)

---

## Report

The full project report is written using the **IEEE conference template** and is available at:

* `Report/report.pdf`

It documents:

* Problem definitions and theoretical background
* Algorithm design and implementation details
* Experimental setups and results
* Contributions and self-evaluation of each team member

---

## Team

* Nguyen Vu Gia Phuong – 52200205
* Nguyen Thanh Phong – 52200198
* Nguyen Thanh Son – 52200287
* Nguyen Thi Thien Nhan – 52200291
* Tran Nhat Minh – 52200218

Supervisor: **M.Sc. Nguyen Thanh An**

---

## Acknowledgements

We would like to thank **M.Sc. Nguyen Thanh An** and the
**Faculty of Information Technology – Ton Duc Thang University** for their guidance, lectures and support throughout the course.
