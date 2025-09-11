# I94-traffic-insights
**Goal:**

Analyze westbound traffic data from Interstate-94 to uncover which factors including time, seasonality, and weather conditions - are most strongly associated with heavy traffic.

![original-7c2def52c14cd6019275237d7bdcb539](https://github.com/user-attachments/assets/3cbc9b5f-7b4d-4240-8954-1434b22f7493)

# Project Overview

Traffic congestion is rarely random. Using a dataset of **48,204 hourly observations (2012–2018),** this project explores how **temporal features** (hour, weekday, month) and **weather patterns** influence traffic volumes. The goal is to move from raw logs to actionable indicators of when and why congestion spikes on I-94.

**Core Questions**

- When during the day and week is traffic heaviest?
- How do seasonal changes affect traffic volume?
- Do weather conditions meaningfully influence traffic flow?

# Dataset

The dataset was curated by John Hogue and made available through the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Metro+Interstate+Traffic+Volume)

- **Observations:** 48,204 (hourly records)
- **Period covered:** Oct 2012 – Sep 2018
- **Features include:** traffic volume, temperature, precipitation (rain/snow), cloud coverage, holiday flags, and weather descriptions.

# Tools & Methods

- **Python libraries:** pandas, numpy, matplotlib, seaborn
- **Environment:** Jupyter Notebook
- **Approach:** data cleaning, exploratory data analysis (EDA), visualization, and simple feature evaluation

# Key Insights

**Time dominates:**
- Weekday rush hours around **7 AM** and **4–6 PM** regularly exceed **6,000–7,000 cars/hour.**
- Business days are consistently heavier than weekends, where traffic often stays below **4,000 cars/hour.**
- Warm months (March–October) average **~5,000 cars/hour,** while winter months show much lighter volumes.

**Weather effects are modest:**
- Temperature correlates weakly with traffic **(+0.13).**
- Most precipitation variables show minimal impact, though certain conditions (e.g., shower snow, light rain with snow, thunderstorms with drizzle) push averages slightly above **5,000 cars/hour.**

Overall, the time-based indicators are far stronger predictors of heavy traffic than weather, but combining both yields a richer understanding of congestion dynamics.
