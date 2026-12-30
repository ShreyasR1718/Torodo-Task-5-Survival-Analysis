# Torodo AI & Machine Learning Internship – Task 5

## Part Lifetime (Survival) Analysis

### Overview
This project analyses industrial machine part lifetimes using survival analysis. It compares Rudrani and Suvarna suppliers using Kaplan–Meier survival curves and evaluates cost-effective replacement strategies.

### Objectives
- Clean and prepare part lifetime data.
- Retain unfinished parts as censored observations.
- Calculate supplier survival probabilities.
- Compare median survival with average failed lifetime.
- Evaluate replacement ages of 60, 90 and 120 days.
- Recommend cost-effective replacement policies.

### Dataset
- Original records: 710
- Invalid records removed: 9
- Valid records retained: 701
- Unfinished parts retained: 80

### Key Results

| Metric | Rudrani | Suvarna |
|---|---:|---:|
| Median survival | 118 days | 181 days |
| Average failed lifetime | 126.69 days | 181.42 days |

### Recommended Replacement Policy

| Part | Supplier | Replacement age |
|---|---|---:|
| Picker | Suvarna | 90 days |
| Shuttle box | Suvarna | 120 days |

These are the lowest-cost options among the three tested replacement ages.

### Technologies
Python, Pandas, Matplotlib, Lifelines, Kaplan–Meier Survival Analysis, Google Colab.

### Conclusion
Suvarna showed better survival performance and lower estimated operating costs per day for both part types. The recommended replacement schedule provides an initial guideline for workshop planning.

**Internship:** Torodo AI & Machine Learning Internship  
**Task:** 5 – Part Lifetime (Survival) Analysis
