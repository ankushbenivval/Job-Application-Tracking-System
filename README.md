<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=2500&pause=600&color=58A6FF&center=true&vCenter=true&width=700&lines=JATS+%E2%80%94+Job+Application+Tracking+System;DSA+Powered+Intelligence+%C2%B7+Built+by+Ankush" alt="Typing SVG" />

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-orange?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-blue?style=for-the-badge&logo=numpy&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-66%20Passing-brightgreen?style=for-the-badge&logo=pytest&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

*A CLI job tracker that actually thinks. Not another CRUD app.*

</div>

---

## 🎯 What It Does

JATS tracks job applications with **real algorithms**, not just filters:

- ⚡ **Sub-ms keyword search** across 86 applications (inverted index)
- 🧠 **Predicts next week's application volume** (least-squares trend)
- 🎯 **Ranks jobs for your skills** (cosine similarity + weighted coverage)
- ⏰ **Auto-prioritizes deadlines** (greedy earliest-first)
- 🔙 **Undo/redo any status change** (stack-based history)
- 📊 **Generates 6 charts** on command (Matplotlib)
- 🧹 **Cleans messy data** with TF-IDF, IQR outliers, median imputation

---

## 🚀 Install & Run

```bash
git clone https://github.com/ankushbenivval/Job-Application-Tracking-System.git
cd Job-Application-Tracking-System
pip install -r requirements.txt
python main.py
```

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

Run tests:
```bash
python -m pytest -q
# 66 passed in 2.34s ✅
```

---

## 🏗️ Architecture

<details open>
<summary><b>Click to expand module flow</b></summary>

<div align="center">

<svg viewBox="0 0 800 320" xmlns="http://www.w3.org/2000/svg" width="100%">
  <defs>
    <linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#58a6ff;stop-opacity:1">
        <animate attributeName="stop-color" values="#58a6ff;#7ee787;#ff7b72;#d2a8ff;#58a6ff" dur="8s" repeatCount="indefinite"/>
      </stop>
      <stop offset="100%" style="stop-color:#d2a8ff;stop-opacity:1">
        <animate attributeName="stop-color" values="#d2a8ff;#58a6ff;#7ee787;#ff7b72;#d2a8ff" dur="8s" repeatCount="indefinite"/>
      </stop>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge><feMergeNode in="coloredBlur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>
  <rect width="800" height="320" fill="#0d1117"/>

  <rect x="300" y="20" width="200" height="55" rx="8" fill="#161b22" stroke="url(#grad1)" stroke-width="2" filter="url(#glow)">
    <animate attributeName="stroke-width" values="2;3;2" dur="3s" repeatCount="indefinite"/>
  </rect>
  <text x="400" y="45" font-family="monospace" font-size="14" fill="#f0f6fc" text-anchor="middle">main.py</text>
  <text x="400" y="62" font-family="monospace" font-size="11" fill="#7ee787" text-anchor="middle">Menu · Filters · Scheduler</text>

  <rect x="50" y="150" width="160" height="60" rx="8" fill="#161b22" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="130" y="175" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">dsa_models.py</text>
  <text x="130" y="195" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">Heap · Stack · Index</text>

  <rect x="250" y="150" width="160" height="60" rx="8" fill="#161b22" stroke="#7ee787" stroke-width="1.5"/>
  <text x="330" y="175" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">data_cleaning.py</text>
  <text x="330" y="195" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">TF-IDF · IQR</text>

  <rect x="450" y="150" width="160" height="60" rx="8" fill="#161b22" stroke="#ff7b72" stroke-width="1.5"/>
  <text x="530" y="175" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">visualizer.py</text>
  <text x="530" y="195" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">6 Charts · Metrics</text>

  <rect x="640" y="150" width="140" height="60" rx="8" fill="#161b22" stroke="#d2a8ff" stroke-width="1.5"/>
  <text x="710" y="175" font-family="monospace" font-size="12" fill="#f0f6fc" text-anchor="middle">numerical.py</text>
  <text x="710" y="195" font-family="monospace" font-size="10" fill="#8b949e" text-anchor="middle">PCA · Least Squares</text>

  <path d="M 400 75 Q 400 110 130 150" fill="none" stroke="#58a6ff" stroke-width="2" stroke-dasharray="8 4">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1s" repeatCount="indefinite"/>
  </path>
  <path d="M 400 75 Q 400 110 330 150" fill="none" stroke="#7ee787" stroke-width="2" stroke-dasharray="8 4">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1.2s" repeatCount="indefinite"/>
  </path>
  <path d="M 400 75 Q 400 110 530 150" fill="none" stroke="#ff7b72" stroke-width="2" stroke-dasharray="8 4">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1.4s" repeatCount="indefinite"/>
  </path>
  <path d="M 400 75 Q 400 110 710 150" fill="none" stroke="#d2a8ff" stroke-width="2" stroke-dasharray="8 4">
    <animate attributeName="stroke-dashoffset" values="12;0" dur="1.6s" repeatCount="indefinite"/>
  </path>
</svg>

</div>

</details>

---

## 🔥 Key Features

| Feature | How |
|---------|-----|
| **O(1) lookups** | Hash-table store, keyed on Application_ID |
| **Instant search** | Inverted index → `index.search("sql python")` |
| **Earliest-deadline-first** | Greedy scheduler + merge sort (O(n log n)) |
| **Min-heap planner** | `heapq` keeps interviews in chronological order |
| **Undo/redo** | Stack of `(app_id, old_status)` pairs |
| **Boolean filters** | AND / OR / NOT / date-range via De Morgan |
| **Skill matching** | Cosine similarity + weighted coverage |
| **Trend prediction** | `y = mx + c` fitted via normal equations |
| **PCA on skills** | SVD-based clustering of job categories |
| **Data cleaning** | TF-IDF terms, IQR outliers, median imputation |

```python
# Example: rank jobs for your skills
top = attractiveness(df, ["python", "sql", "excel"], weights={
    "match": 0.5, "salary": 0.3, "interview_rate": 0.2
})
```

---

## 📊 Sample Output

```bash
$ python main.py  →  Menu 11 (Analytics)

Total applications : 86
Response rate      : 39.5%
Interview rate     : 30.2%
Offer rate         : 9.3%
Mean salary        : ₹54,321

Funnel: 86 → 34 → 26 → 8
```

---

## 🛠️ Tech Stack

`Python 3.10+` · `Pandas` · `NumPy` · `Matplotlib` · `pytest` · `GitHub Actions`

---

## 📁 Structure

```
├── main.py              # Menu, filters, scheduler, Tracker class
├── dsa_models.py        # Hash table, heap, stack, merge sort, index
├── data_cleaning.py     # Cleaning pipeline (raw → applications.csv)
├── visualizer.py        # Charts, metrics, funnel
├── numerical_models.py  # Least squares, skill matching, PCA
├── generate_dataset.py  # Synthetic data generator
├── test_*.py            # 66 tests across 5 files
├── applications.csv     # Cleaned dataset (86 records)
└── requirements.txt
```

---

## 📄 License

MIT © 2026 Ankush Beniwal

---

## 📬 Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ankushbenivval-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ankushbenivval)
[![Instagram](https://img.shields.io/badge/Instagram-ankushbenivval-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/ankushbenivval)
[![Telegram](https://img.shields.io/badge/Telegram-ankushbenivval-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ankushbenivval)
[![Discord](https://img.shields.io/badge/Discord-ankushbenivval-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/727029411198795796)
[![GitHub](https://img.shields.io/badge/GitHub-ankushbenivval-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ankushbenivval)

<br>

<img src="https://komarev.com/ghpvc/?username=ankushbenivval&style=for-the-badge&label=Repo+Views" alt="Repo Views">

<br>
<br>

**⭐ Star this repo if it helped you learn!**

</div>

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=70&section=footer"/>
</div>