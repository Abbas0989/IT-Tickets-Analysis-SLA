Exploratory analysis of 1,000 synthetic IT support tickets to identify what drives SLA breaches, using Python, pandas, and NumPy.

# IT Support Ticket SLA Analysis

Analysis of 1,000 synthetic IT support tickets to find what drives SLA breaches.

## What I did
- Generated a synthetic dataset with pandas and NumPy (seeded for reproducibility)
- Explored breach rates by category, priority and team using groupby
- Visualized resolution time distribution

## Key findings
- Server tickets breach the SLA ~66% of the time; Software Bug ~26%
- Login, Email and Network tickets rarely breach
- Priority and team had no meaningful effect

## Tools
Python, pandas, NumPy, matplotlib

## How to run
pip install pandas numpy matplotlib
python analysis.py
