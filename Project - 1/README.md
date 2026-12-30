<div align="center">

# 🎯 Expectation Decider

### 🎲 Probability • ⭕ Venn Diagram • 📋 Contingency Table • 🧠 Bayes' Theorem

<img src="https://img.shields.io/badge/PYTHON-Probability_Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/EDUCATION-Analytics-1F3A8A?style=for-the-badge">
<img src="https://img.shields.io/badge/DATASET-200_Students-F2C811?style=for-the-badge">

**🎓 Student Data → 🎲 Probability → 🔗 Relationships → 💡 Better Decisions**

</div>

---

## ✨ Project Overview

**Expectation Decider** is a Mathematics & Advanced Statistics project (PR 1) that uses probability to study student exam results. It looks at how study hours, attendance and group discussion relate to passing, with theory solved by hand and calculations done in Python.

> 💡 **Main Notebook:** `Project - 1 (practical).ipynb`

---

## 🧩 Questions Covered

| Question | Topic | Solved In |
|---|---|---|
| **Q1** | Probability basics, terminology and event examples | Theory |
| **Q2** | Empirical and theoretical probability | Theory |
| **Q3** | Random variable and probability distribution | Theory + Python |
| **Q4** | Venn diagram | Python |
| **Q5** | Contingency table and probabilities | Theory + Python |
| **Q6** | Relationships between events | Theory + Python |
| **Q7** | Bayes' theorem | Theory + Python |

---

## 📖 Probability Basics

**Probability** is the ratio of favourable outcomes to the total number of possible outcomes.

| Term | Meaning |
|---|---|
| 🧪 **Experiment** | A process or action that produces an outcome |
| 🎯 **Outcome** | A single possible result of an experiment |
| 🌐 **Sample Space (S)** | The set of all possible outcomes |
| 📦 **Event (E)** | A specific subset of outcomes we are interested in |
| 📈 **P(E)** | The chance that event E occurs |

**Event examples from the dataset:**
- ✅ Selecting a student who passed the final exam
- 📚 Selecting a student who studies more than 10 hours
- 💬 Selecting a student who joins group discussions

### ⚖️ Types of Probability

| Type | Based On | Formula |
|---|---|---|
| **Empirical** | Real observations or a dataset | Times event occurred / Total trials |
| **Theoretical** | Mathematical logic with equally likely outcomes | Favourable outcomes / Possible outcomes |

---

## 🎲 Probability Distribution

**X** = number of students who pass out of 3 randomly selected students, using the binomial formula with **p = 0.91** and **q = 0.09**.

| X (Passed) | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **P(X = x)** | 0.0007 | 0.0221 | 0.2236 | 0.7536 |

📌 **Mean (np):** 2.73 &nbsp;&nbsp; 📌 **Variance (npq):** 0.25

---

## ⭕ Venn Diagram Preview

<p align="center">
<img src="Output/venn_diagram.png" alt="Venn diagram of study hours and attendance" width="65%">
</p>

| Region | Students |
|---|---|
| 📚 Only study hours > 10 | 61 |
| 📅 Only attendance > 80% | 35 |
| 🤝 Both conditions | 58 |
| ➖ Neither condition | 46 |

**58 students** study more than 10 hours **and** have attendance above 80%.

---

## 📋 Contingency Table

| Group Discussion | Fail | Pass | Total |
|---|---|---|---|
| **No** | 13 | 59 | **72** |
| **Yes** | 5 | 123 | **128** |
| **Total** | **18** | **182** | **200** |

---

## 🔗 Understanding Relationships

**A** = joins group discussion, **B** = passes the final exam

| Check | Value |
|---|---|
| P(A) | 0.64 |
| P(B) | 0.91 |
| P(A ∩ B) | 0.61 |
| P(A) × P(B) | 0.58 |
| P(B \| A) | 0.96 |

- 🔸 **Not independent:** P(A ∩ B) is not equal to P(A) × P(B).
- 🔸 **Not mutually exclusive:** P(A ∩ B) is not zero.

---

## 🧠 Bayes' Theorem

**Given:** P(High \| Pass) = 0.70, P(High \| Fail) = 0.40, P(High) = 0.60

**Step 1:** Find P(Pass) using the total probability theorem.

```text
0.60 = 0.70 × P(Pass) + 0.40 × (1 − P(Pass))
P(Pass) = 0.6667
```

**Step 2:** Apply Bayes' theorem.

```text
P(Pass | High) = (0.70 × 0.6667) / 0.60 = 0.7778
```

> 🏆 A student with high attendance has about a **77.8%** chance of passing.

---

## 📌 Key Results & Analysis

| Metric | Result |
|---|---|
| ✅ **P(Pass)** | 0.91 |
| 🎲 **Mean passes out of 3 students** | 2.73 |
| 📏 **Variance** | 0.25 |
| 🤝 **Joint:** P(Discussion and Pass) | 0.615 |
| 📊 **Marginal:** P(Pass) | 0.91 |
| 🎯 **Conditional:** P(Pass \| Discussion) | 0.961 |
| 🧠 **Bayes:** P(Pass \| High Attendance), from given values | 0.778 |

> 🔗 **Conclusion:** Group discussion and passing are **dependent** events. Students who joined discussions passed more often (96.1%) than students overall (91%).

---

## 🗃️ Dataset

Source file: `expectation_decider_dataset.csv`

| Column | Purpose |
|---|---|
| `study_hours` | Hours studied |
| `attendance` | Attendance percentage |
| `group_discussion` | Participation (Yes / No) |
| `previous_test_score` | Previous test score |
| `final_exam_pass` | Final result (Pass / Fail) |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python** | Probability calculations |
| **Pandas** | Data loading and cross-tabulation |
| **Matplotlib & matplotlib-venn** | Venn diagram |
| **Jupyter Notebook** | Code and outputs |

---

## ▶️ How to Use

```bash
pip install pandas matplotlib matplotlib-venn jupyter
jupyter notebook "Project - 1 (practical).ipynb"
```

---

## 📁 Project Structure

```text
📦 Project - 1
│
├── 📓 Project - 1 (practical).ipynb
├── 📄 Project - 1 (theory).pdf
├── 🗃️ expectation_decider_dataset.csv
├── 📝 README.md
└── 📁 Output
    └── venn_diagram.png
```

---

## 👨‍💻 Author

<div align="center">

### 🌟 Ayush Donga

**B.Sc IT Student**

`🐍 Python` · `📊 Pandas` · `🎲 Probability` · `📈 Statistics`

</div>

---

<div align="center">

### 🎓 Turn student data into meaningful insights. 🚀

</div>
