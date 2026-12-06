<div align="center">

<!-- Animated gradient header -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&duration=2500&pause=800&color=58A6FF&center=true&vCenter=true&width=700&lines=JATS+%E2%80%94+Job+Application+Tracking+System;DSA+Powered+Intelligence;Built+with+Python+%C2%B7+Pandas+%C2%B7+NumPy" alt="Typing SVG" />

<br>

### *Not another CRUD app. A data-structures-powered intelligence layer for your job search.*

<br>

<!-- Animated shields -->
<img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white&labelColor=306998" alt="Python">
<img src="https://img.shields.io/badge/DSA-Algorithms-orange?style=for-the-badge&logo=datastructures&logoColor=white" alt="DSA">
<img src="https://img.shields.io/badge/Tests-66%20Passing-brightgreen?style=for-the-badge&logo=pytest&logoColor=white" alt="Tests">
<img src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="CI">
<img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge&logo=opensource&logoColor=white" alt="License">

</div>

---

<!-- Animated SVG Architecture Diagram -->
<div align="center">

### 🏗️ System Architecture

<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" width="100%">
  <!-- Animated background grid -->
  <defs>
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#30363d" stroke-width="0.5" opacity="0.3"/>
    </pattern>
    <linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#58a6ff;stop-opacity:1">
        <animate attributeName="stop-color" values="#58a6ff;#7ee787;#ff7b72;#d2a8ff;#58a6ff" dur="8s" repeatCount="indefinite"/>
      </stop>
      <stop offset="100%" style="stop-color:#d2a8ff;stop-opacity:1">
        <animate attributeName="stop-color" values="#d2a8ff;#58a6ff;#7ee787;#ff7b72;#d2a6ff" dur="8s" repeatCount="indefinite"/>
      </stop>
    </linearGradient>
    <linearGradient id="card-grad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#21262d;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#161b22;stop-opacity:1"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>
  
  <rect width="800" height="500" fill="#0d1117"/>
  <rect width="800" height="500" fill="url(#grid)"/>
  
  <!-- Core Module (Animated pulse) -->
  <rect x="300" y="20" width="200" height="60" rx="8" fill="url(#card-grad)" stroke="url(#grad1)" stroke-width="2" filter="url(#glow)">
    <animate attributeName="stroke-width" values="2;3;2" dur="3s" repeatCount="indefinite"/>
  </rect>
  <text x="400" y="45" font-family="monospace" font-size="13" fill="#f0f6fc" text-anchor="middle">main.py</text>
  <text x="400" y="65" font-family="monospace" font-size="11" fill="#7ee787" text-anchor="middle">Menu · Scheduler · Filters</text>

  <!-- Module 2 -->
  <rect x="50" y="150" width="180" height="70" rx="8" fill="url(#card-grad)" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="140" y="175" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">dsa_models.py</text>
  <text x="140" y="195" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">Hash Table · Heap · Stack</text>
  <text x="140" y="210" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">Merge Sort · Index</text>

  <!-- Module 3 -->
  <rect x="280" y="150" width="180" height="70" rx="8" fill="url(#card-grad)" stroke="#7ee787" stroke-width="1.5"/>
  <text x="370" y="175" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">data_cleaning.py</text>
  <text x="370" y="195" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">TF-IDF · Imputation</text>
  <text x="370" y="210" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">IQR Outliers</text>

  <!-- Module 4 -->
  <rect x="510" y="150" width="180" height="70" rx="8" fill="url(#card-grad)" stroke="#ff7b72" stroke-width="1.5"/>
  <text x="600" y="175" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">visualizer.py</text>
  <text x="600" y="195" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">6 Charts · Funnel</text>
  <text x="600" y="210" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">Metrics Dashboard</text>

  <!-- Module 5 -->
  <rect x="280" y="300" width="240" height="70" rx="8" fill="url(#card-grad)" stroke="#d2a8ff" stroke-width="1.5"/>
  <text x="400" y="325" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">numerical_models.py</text>
  <text x="400" y="345" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">Least Squares · Cosine Sim</text>
  <text x="400" y="360" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">PCA · Weighted Scoring</text>

  <!-- Animated data flow lines -->
  <path d="M 400 80 Q 400 115 230 150" fill="none" stroke="#58a6ff" stroke-width="2" stroke-dasharray="8 4" opacity="0.8">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1s" repeatCount="indefinite"/>
  </path>
  <path d="M 400 80 Q 400 115 370 150" fill="none" stroke="#7ee787" stroke-width="2" stroke-dasharray="8 4" opacity="0.8">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1.2s" repeatCount="indefinite"/>
  </path>
  <path d="M 400 80 Q 400 115 600 150" fill="none" stroke="#ff7b72" stroke-width="2" stroke-dasharray="8 4" opacity="0.8">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1.4s" repeatCount="indefinite"/>
  </path>
  <path d="M 400 80 Q 400 200 400 300" fill="none" stroke="#d2a8ff" stroke-width="2" stroke-dasharray="8 4" opacity="0.8">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1.6s" repeatCount="indefinite"/>
  </path>

  <!-- Data store -->
  <ellipse cx="140" cy="380" rx="80" ry="40" fill="url(#card-grad)" stroke="#f0883e" stroke-width="1.5"/>
  <text x="140" y="375" font-family="monospace" font-size="11" fill="#f0f6fc" text-anchor="middle">applications.csv</text>
  <text x="140" y="395" font-family="monospace" font-size="9" fill="#8b949e" text-anchor="middle">86 records · 21 skills</text>
  
  <path d="M 220 380 Q 250 380 280 350" fill="none" stroke="#f0883e" stroke-width="1.5" stroke-dasharray="4 4" opacity="0.6">
    <animate attributeName="stroke-dashoffset" values="8;0" dur="2s" repeatCount="indefinite"/>
  </path>
</svg>

</div>

---

## 📖 The Story

<details open>
<summary><b>💡 Why JATS is different</b></summary>

<br>

> Most job trackers are **spreadsheets with delusions of grandeur**.
> 
> We built **JATS** as a 5-person team project to solve a real problem: tracking **86+ applications** across companies, roles, deadlines, and interview stages — with actual intelligence behind it.

<br>

**The result?** A CLI application that:

</details>

<br>

<!-- 3D Card grid -->
<table>
<tr>
<td width="25%" align="center" style="background:#161b22;border-radius:12px;padding:20px;border:1px solid #30363d;">

### ⚡
**Sub-ms Search**
<sub>Inverted index finds  
"python sql" across  
86 records in <1ms</sub>

</td>
<td width="25%" align="center" style="background:#161b22;border-radius:12px;padding:20px;border:1px solid #30363d;">

### 🧠
**Trend Prediction**
<sub>Least-squares fits  
predicts next week's  
application volume</sub>

</td>
<td width="25%" align="center" style="background:#161b22;border-radius:12px;padding:20px;border:1px solid #30363d;">

### 🎯
**Skill Matching**
<sub>Cosine similarity +  
weighted coverage  
ranks jobs for YOU</sub>

</td>
<td width="25%" align="center" style="background:#161b22;border-radius:12px;padding:20px;border:1px solid #30363d;">

### ⏰
**Smart Priority**
<sub>Greedy algorithm  
earliest-deadline-first  
auto-scheduling</sub>

</td>
</tr>
</table>

---

## 🚀 Quick Start

```bash
git clone https://github.com/ankushbenivval/Job-Application-Tracking-System.git
cd Job-Application-Tracking-System
pip install -r requirements.txt
python main.py
```

<details>
<summary><b>📋 View 14-option menu output</b></summary>

```
============== JATS MAIN MENU ==============
  1. Add job              8. Search by keyword
  2. Update status        9. Interview planner
  3. Undo last status    10. Upcoming deadlines
  4. Redo last status    11. Analytics & charts
  5. Filter jobs         12. Models & job ranking
  6. Sort jobs           13. Save
  7. Show recent         14. Exit
============================================
```

</details>

---

## 🔥 Features Deep-Dive

<table>
<tr>
<td>

### 📦 Module 2 — Data Structures

```python
# Hash table for O(1) lookups
store = ApplicationStore()
app = store.get(105)  # ← instant

# Min-heap for interviews
heapq.heappush(planner._heap,
    (moment, count, app_id, when))

# Stack-based undo/redo
store.undo_last_change()
# → (105, "Applied")

# Merge sort: O(n log n)
sorted_apps = merge_sort(apps,
    key=lambda a: a.salary,
    reverse=True)
```

</td>
<td>

### 🧹 Module 3 — Data Cleaning

```python
# 5-step pipeline
df = standardize_text(raw)
df = fix_dates(df)  # 5 formats
df = remove_duplicates(df)
df = fill_missing(df)  # median
df = normalise_salary(df)  # [0,1]

# TF-IDF on job descriptions
tfidf = tfidf_top_terms(df, top=10)
# → ("python", 0.234, 42)
# → ("sql", 0.198, 35)

# IQR outlier detection
outliers = salary_outliers(df)
```

</td>
</tr>
<tr>
<td>

### 📊 Module 4 — Visualization

```python
# 6 chart types, one call
make_all_charts(df, folder="fig")

# Summary metrics
m = summary_metrics(df)
# → response_rate: 39.5%
# → interview_rate: 30.2%
# → offer_rate: 9.3%

# Funnel analysis
funnel_counts(df)
# → {"Applications": 86,
#    "Reply": 34,
#    "Interview": 26,
#    "Offer": 8}
```

</td>
<td>

### 🧮 Module 5 — Numerical Models

```python
# Least-squares trend fit
fit = weekly_trend(df)
# → y = 0.4321x + 5.6789
# → R² = 0.612

# Cosine similarity matching
cosine, coverage = match_skills(
    candidate, J)

# Weighted attractiveness
score = 0.5*coverage +
        0.3*salary +
        0.2*interview_rate

# PCA on skill matrix
p = pca(J, k=2)
# → PC1: analytics cluster
# → PC2: backend cluster
```

</td>
</tr>
</table>

---

## 📸 Live Terminal Output

<table>
<tr>
<td width="50%">

```bash
$ python main.py

Loaded 86 applications from applications.csv.

Enter choice (1-14): 8
  Keywords: sql python

ID  Company     Role              Date        Salary Status
105 Deloitte    Data Analyst      2026-10-10   72000  Interviewing
102 TCS         Python Developer  2026-09-20   58000  Interviewing
101 Infosys     Data Analyst      2026-10-02   65000  Applied
(3 results)
```

</td>
<td width="50%">

```bash
$ python main.py  (Analytics)

Total applications : 86
  Applied      : 52
  Interviewing : 18
  Offered      : 8
  Rejected     : 8

Response rate      : 39.5%
Interview rate     : 30.2%
Offer rate         : 9.3%
Mean salary        : ₹54,321

Funnel: 86 → 34 → 26 → 8
```

</td>
</tr>
</table>

---

## 🧪 Testing & CI/CD

<details open>
<summary><b>✅ 66 Tests Passing Across 3 Python Versions</b></summary>

<br>

```bash
$ python -m pytest -v

test_main.py::test_and_filter        PASSED  [  1%]
test_main.py::test_or_filter         PASSED  [  3%]
test_main.py::test_undo_redo         PASSED  [  5%]
test_dsa_models.py::test_hash_lookup PASSED  [  8%]
test_dsa_models.py::test_min_heap    PASSED  [ 10%]
test_visualizer.py::test_metrics     PASSED  [ 12%]
test_numerical_models.py::test_ls    PASSED  [ 15%]
...
══════════════════════════════════════════════
✅ 66 passed in 2.34s
══════════════════════════════════════════════
```

<br>

**CI/CD Pipeline** (Every push):

| Job | Python 3.10 | Python 3.11 | Python 3.12 |
|-----|-------------|-------------|-------------|
| pytest | ✅ | ✅ | ✅ |
| import-check | ✅ | ✅ | ✅ |
| flake8 | ✅ | ✅ | ✅ |

</details>

---

## 👥 The Team

<table>
<tr>
<th width="20%">Module</th>
<th width="30%">Name</th>
<th width="50%">Focus</th>
</tr>
<tr>
<td align="center"><b>1</b></td>
<td>

🔗 **[Ankush Beniwal](https://www.linkedin.com/in/ankushbenivval)**  
<sub>US2603AIH59</sub>

</td>
<td>

**Core Logic & Integration**  
Menu system · Boolean algebra · Greedy scheduler · Tracker class

</td>
</tr>
<tr>
<td align="center"><b>2</b></td>
<td>

**Aakar Bhardwaj**  
<sub>US2603AIH57</sub>

</td>
<td>

**Data Structures**  
Hash tables · Min-heaps · Stacks · Merge sort · Inverted index

</td>
</tr>
<tr>
<td align="center"><b>3</b></td>
<td>

**Kartik Bhardwaj**  
<sub>US2604AIH23</sub>

</td>
<td>

**Data Pipeline**  
Cleaning · TF-IDF · IQR outliers · Validation · Imputation

</td>
</tr>
<tr>
<td align="center"><b>4</b></td>
<td>

**Prince Bhadra**  
<sub>US2603AIH35</sub>

</td>
<td>

**Visualization**  
6 chart types · Metrics dashboard · Funnel analysis

</td>
</tr>
<tr>
<td align="center"><b>5</b></td>
<td>

**Abhishek Bhardwaj**  
<sub>US2604CDH04</sub>

</td>
<td>

**Numerical Models**  
Least squares · Cosine similarity · PCA · Weighted scoring

</td>
</tr>
</table>

---

## 📊 Dataset & Algorithms at a Glance

<details open>
<summary><b>📈 Dataset: 86 applications across 4 months</b></summary>

| Metric | Value | Distribution |
|--------|-------|--------------|
| **Date Range** | 2026-07-01 → 11-03 | `<div style="background:#238636;height:8px;width:100%;border-radius:4px"></div>` |
| **Companies** | 12 | `<div style="background:#1f6feb;height:8px;width:85%;border-radius:4px"></div>` |
| **Roles** | 6 | `<div style="background:#da3633;height:8px;width:60%;border-radius:4px"></div>` |
| **Skills Vocabulary** | 21 | `<div style="background:#a371f7;height:8px;width:90%;border-radius:4px"></div>` |
| **Avg Salary** | ₹54,321 | `<div style="background:#f0883e;height:8px;width:75%;border-radius:4px"></div>` |

</details>

<details>
<summary><b>⚙️ Algorithms Used</b></summary>

| Category | Algorithm | Complexity |
|----------|-----------|------------|
| **Sorting** | Merge Sort | O(n log n) |
| **Priority Queue** | Min-Heap (heapq) | O(log n) push/pop |
| **Search** | Inverted Index + Intersection | O(k) where k = matches |
| **Scheduling** | Greedy (EDF) | O(n²) greedy / O(n log n) with sort |
| **Matching** | Cosine Similarity | O(n) vectorized (NumPy) |
| **Fitting** | Normal Equations (AᵀA) | O(n·p²) |
| **Dimensions** | PCA via SVD | O(min(n,p)²·max(n,p)) |
| **Statistics** | TF-IDF, IQR | O(n) tokenization |

</details>

---

## 📂 Project Structure

```
Job-Application-Tracking-System/
├── 📄 main.py                  # Module 1: Core logic, menu, scheduler
├── 📄 dsa_models.py            # Module 2: Data structures (OOP)
├── 📄 data_cleaning.py         # Module 3: Cleaning pipeline
├── 📄 visualizer.py            # Module 4: Charts & metrics
├── 📄 numerical_models.py      # Module 5: ML-style models
├── 📄 generate_dataset.py      # Synthetic data generator
│
├── 🧪 test_main.py             # 18 integration tests
├── 🧪 test_dsa_models.py       # 12 DSA unit tests
├── 🧪 test_data_cleaning.py    # 10 cleaning tests
├── 🧪 test_visualizer.py       # 14 visualization tests
├── 🧪 test_numerical_models.py # 12 numerical model tests
│
├── 📊 applications.csv         # Cleaned dataset (86 records)
├── 📊 raw_applications.csv     # Raw input
├── 📊 true_dates.csv           # Reference dates
│
├── ⚙️ requirements.txt         # Dependencies
├── ⚙️ pyproject.toml           # Python packaging
├── ⚙️ .gitignore               # Exclusions
├── 📜 LICENSE                  # MIT License
└── 🔄 .github/workflows/ci.yml # GitHub Actions pipeline
```

---

## 🚧 Roadmap

<div align="center">

<table>
<tr>
<th>🎨 Frontend</th>
<th>🤖 AI/ML</th>
<th>☁️ Infrastructure</th>
</tr>
<tr>
<td width="33%">

- [ ] FastAPI backend
- [ ] React/Plotly dashboard
- [ ] Mobile-responsive UI

</td>
<td width="33%">

- [ ] Resume skill extraction (NLP)
- [ ] Job recommendations
- [ ] Cover letter generator

</td>
<td width="33%">

- [ ] PostgreSQL migration
- [ ] Docker containerization
- [ ] Cloud deployment

</td>
</tr>
</table>

</div>

---

## 📬 Connect

<div align="center">

<a href="https://www.linkedin.com/in/ankushbenivval">
  <img src="https://img.shields.io/badge/LinkedIn-Ankush_Beniwal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/ankushbenivval">
  <img src="https://img.shields.io/badge/GitHub-ankushbenivval-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>

<br>
<br>

<img src="https://komarev.com/ghpvc/?username=ankushbenivval&style=for-the-badge&label=Profile+Views" alt="Profile Views">

<br>
<br>

*Built with ❤️ by a team of 5 engineers who believe CS fundamentals still matter.*

</div>

<div align="center">

### ⭐ **Star this repo if it helped you learn!**

<br>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=80&section=footer"/>

</div>