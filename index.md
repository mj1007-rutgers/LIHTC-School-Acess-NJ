---
title: Family LIHTC Developments in the past decade and School Performance in New Jersey
---

*Megha Jhawar · Command Line GIS · Fall 2026*

## Introduction

> **To be added: ** why school access matters for families in LIHTC housing, how New Jersey's QAP rewards proximity to proficient schools

## Data and approach

This project looks at **94 family LIHTC developments** awarded in New Jersey between 2015 and 2025, the state's **2,508 public schools** (adult education excluded), and school district boundaries.

- Each development is matched to the school district it sits in.
- Distance is measured in a straight line from each development to the nearest public school **in the same school district**. Half a mile and three miles are the distances used in the QAP's school criteria.
- School performance is the 2024-25 share of students proficient in ELA and math, compared with the state average (NJSLA for grades 3–10; NJGPA for high schools). K–2 schools take no state tests.
- "QAP school points" are the points each application received for proximity to proficient schools. Point breakdowns are not available for 2015, 2017, 2018 and 2021.

>  **Data Sources and Gaps:** 

## Family LIHTC developments and public schools

> **Map 1:** purpose

![Map 1: family LIHTC developments and public schools in New Jersey](LIHTC%20and%20Public%20Schools%20NJ.png)

*Map 1. All 94 family LIHTC developments awarded 2015–2025 (squares) and New Jersey's public schools (dots), with school district and county boundaries.*

## Family LIHTC developments awarded school points and Number of schools in the School District
> **Map 2** purpose

![Map 2: family LIHTC by award period and QAP school points, with number of schools per school district](LIHTC%20by%20School%20points%20and%20Schools%20in%20the%20district.png)

*Map 2. Shape shows the award period (circle = before 2018, triangle = 2018 or later); green marks the 27 developments that claimed QAP school points. Districts are shaded by number of public schools.*

## How close are new developments to a school in their own district?

> **Map 3** purpose
![Map 3: family LIHTC awarded 2018 or later and distance to a school in the same district](LIHTC%20by%20School%20distance.png)

*Map 3. Family LIHTC awarded 2018 or later (triangles; green = claimed school points). Districts are colored by whether all, some or none of their developments are within ½ mile of a public school in the same district.*

| District group (2018 or later) | Districts |
|---|---|
| All developments within ½ mile of a same-district school | 19 |
| Some within ½ mile | 2 |
| None within ½ mile (all within ½–3 miles) | 29 |

## Explore: the schools near each development

> **Interactive Map:** 
*Hover over a triangle for a summary; click it for the nearby schools, their district and test scores. Use the box at the top right to turn layers on and off. [Open the map full screen](awarded_developments_and_school_performance.html).*
> 
<iframe src="awarded_developments_and_school_performance.html" width="100%" height="650" style="border:1px solid #ddd;" title="Interactive map of family LIHTC developments and nearby schools"></iframe>

| Best same-district school within ½ mile | Developments |
|---|---|
| Above the state average in ELA and math | 14 |
| Above average in one subject | 2 |
| Only below-average schools | 26 |
| Nearby schools have no test data (K–2) | 5 |

> **Any Patterns that show up:** 

## Data sources

- Family LIHTC awards and QAP scoring, 2015–2025: New Jersey Housing and Mortgage Finance Agency (NJHMFA), compiled and geocoded by the author.
- School performance, 2024-25: New Jersey Department of Education, School Performance Reports.
- Public school locations, 2024-25: compiled and geocoded by the author.
- School district boundaries: U.S. Census Bureau school district boundaries (elementary, secondary and unified).
- County boundaries: NJGIN, 2021.
- Basemap: Esri World Topographic Map.
