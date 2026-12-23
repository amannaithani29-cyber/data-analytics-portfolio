# Call Centre WFM and MIS Dashboard (Excel)

![Dashboard](WFM_Call_Centre_Dashboard.png)

## Problem

A call centre operations manager needs one view of how the 4 queues are performing against the 80/20 service level target, where staffing falls short, and how each team performs.

## Data

Simulated dataset modelled on my MIS and workforce management reporting work: 736 queue-day records (July to December 2025) and 3,300 agent-day records for 50 agents (October to December 2025). No real company data.

## What I built

A single-sheet dashboard driven entirely by formulas, so every number updates when the data changes.

| Part | How |
|------|-----|
| Queue filter | Data validation dropdown; every KPI and chart recalculates for the chosen queue |
| KPI tiles | Calls offered, service level, abandon rate, average handle time, shrinkage |
| Weighted averages | Service level and AHT weighted by call volume with helper columns and SUMIFS, because a plain average of daily percentages overstates small days |
| Trend chart | Monthly service level against the 80% target |
| Queue comparison | Service level by queue |
| Demand pattern | Average calls per day by weekday |
| Team scorecard | Adherence, calls per day, AHT, QA score and absence by team, with data bars and colour scales |

## Key insights

Service level averages 70%, well short of the 80% target in every month. Technical Support is the weakest queue at about 64%, while Billing comes closest to target at about 77%, which points to moving staff from Billing to Technical Support. Monday is the busiest day, about 14% above the Tuesday to Thursday average, so Monday schedules need more agents. Team D has the highest QA score and the lowest AHT, so it is a good model for coaching other teams.

## Files

`WFM_Call_Centre_Dashboard.xlsx` contains the Dashboard, Calc, QueueDaily and AgentDaily sheets. Pick a queue in the yellow cell on the Dashboard sheet.
