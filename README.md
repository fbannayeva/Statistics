#  Statistical Foundations & A/B Testing

A structured series of Jupyter Notebooks covering core probability distributions, hypothesis testing, and experimental design — from fundamentals to practical A/B testing workflows.

---

##  Repository Structure

```
├── 01_probability_distributions_overview.ipynb
├── 02_bernoulli_binomial_central_limit_theorem.ipynb
├── 03_poisson_and_binomial_distributions.ipynb
├── 04_hypothesis_testing_errors_critical_values.ipynb
├── 05_ab_testing_statistical_inference.ipynb
└── README.md
```

---

##  Notebook Descriptions

### `01_probability_distributions_overview.ipynb`
An introduction to probability distributions — what they are, how they differ, and when to use each one. Covers the distinction between discrete and continuous distributions and provides intuition for selecting the right distribution based on the data-generating process.

**Key topics:** Discrete vs. continuous distributions · PDF & CDF · Common distribution families · Use-case decision guide

---

### `02_bernoulli_binomial_central_limit_theorem.ipynb`
Deep dive into two foundational discrete distributions and the theorem that bridges them to the normal world. Explains how the Binomial distribution emerges from repeated Bernoulli trials, and demonstrates the Central Limit Theorem (CLT) through simulation.

**Key topics:** Bernoulli trials · Binomial distribution · Law of Large Numbers · CLT proof by simulation · Sampling distributions

---

### `03_poisson_and_binomial_distributions.ipynb`
A focused comparison of the Poisson and Binomial distributions — when they overlap, when they diverge, and how the Poisson distribution emerges as a limiting case of the Binomial. Includes real-world use cases such as event arrival rates and count data.

**Key topics:** Poisson process · Rate parameter λ · Binomial-to-Poisson approximation · Count data modeling

---

### `04_hypothesis_testing_errors_critical_values.ipynb`
A practical guide to the mechanics of statistical hypothesis testing. Covers the logic of null and alternative hypotheses, how to calculate and interpret critical values, and the trade-offs between Type I and Type II errors.

**Key topics:** Null & alternative hypotheses · Significance level (α) · p-values · Critical values · Type I error (false positive) · Type II error (false negative) · Statistical power

---

### `05_ab_testing_statistical_inference.ipynb`
End-to-end walkthrough of A/B testing as applied in product and business settings. Covers experimental design, sample size calculation, test execution, and result interpretation using the statistical foundations built in the previous notebooks.

**Key topics:** Experiment design · Control vs. treatment groups · Sample size & power analysis · Z-test / t-test for proportions and means · Interpreting results · Common pitfalls (peeking, multiple comparisons)

---

##  Requirements

```bash
pip install numpy pandas matplotlib seaborn scipy statsmodels jupyter
```

Or with conda:

```bash
conda install numpy pandas matplotlib seaborn scipy statsmodels jupyter
```

---

##  Getting Started

```bash
git clone https://github.com/fbannayeva/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
jupyter notebook
```

Then open the notebooks in order, starting from `01_`.

---

##  Learning Path

The notebooks are designed to be followed sequentially:

```
Distributions Overview
        ↓
Bernoulli · Binomial · CLT
        ↓
Poisson vs. Binomial
        ↓
Hypothesis Testing & Error Types
        ↓
A/B Testing (Capstone)
```

Each notebook builds on concepts introduced in the previous one, culminating in a full A/B testing workflow grounded in rigorous statistical theory.

---


---

##  License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
