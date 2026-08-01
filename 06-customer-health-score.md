# 06 - Customer Health Score Framework

Score 0-100, update weekly.

Factor | Weight | Measure
Product Usage | 40% | Logins/week, Key actions
Support Experience | 25% | Open tickets, Last CSAT
Relationship | 20% | Last QBR, Champion engagement
Business | 15% | Renewal in <60 days, Payment health

Scoring:
80-100 Green = Healthy - Ask for advocacy
60-79 Yellow = At risk - Proactive check-in
0-59 Red = Critical - Execute Save Playbook

Automation: IF Health < 60 AND Renewal < 45 days THEN Create Task Save Call + Notify CS Lead + Send Loom
