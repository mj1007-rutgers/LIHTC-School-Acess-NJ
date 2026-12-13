# Family LIHTC Developments in the past decade and School Performance in New Jersey
*Megha Jhawar · Command Line GIS · Fall 2026*

# Introduction

The project maps school proximity and performance with regard to 9% Low Income Housing Tax Credit developments awarded in NJ since 2015. 

The New Jersey Qualified Allocation Plan dictates which developments can be awarded tax credits in a given year. It is done through a scoring system, which is updated and revised based on the state's agenda and goals. In 2018, NJHFMA introduced schools as a category in which developments could score 1-3 points, rewarding developments for their proximity to proficient schools. Through this project, I am attempting to locate how many developments are built around such schools that can provide access to good education for children from low-income families. 

# Data and approach

This project looks at **94 9% family LIHTC developments** awarded in New Jersey between 2015 and 2025, the state's **2,508 public schools** (adult education excluded), and school district boundaries.

- Each development is matched to the school district it sits in.
- Distance is measured in a straight line from each development to the nearest public school **in the same school district**. Half a mile and three miles are the distances used in the QAP's school criteria.
- School performance is the 2024-25 share of students proficient in ELA and math, compared with the state average (NJSLA for grades 3–10; NJGPA for high schools). K–2 schools take no state tests.
- "QAP school points" are the points each application received for proximity to proficient schools. Point breakdowns are not available for 2015, 2017, 2018 and 2021.

**Data Sources and Gaps:** 
- LIHTC Family Development Awarded - The LIHTC development dataset was manually compiled by the author from NJHFMA data on awarded developments from 2015 to 2025. In 2018 and 2021, there was no breakdown of the points scored; these are shown as 'not recorded' in the maps below.
- Public School in NJ - The Public School dataset, from NJ Department of Education, needed to be cleaned and extracted to use the median growth rate of students in English Language Arts(ELA) and Math scores, along with children from economically disadvantaged backgrounds. 
- ACS 2020-2024 Population and Children (18 years and below) - Children (18 years or below) below peverty level at the scale of school districts is a small population group, due to which the CV for most of the school districts is higher than 40. Because of this, Population below poverty level was added as a variable in the interactive map.
- LIHTC and School points is spatially joined to Unified School Districts polygons to ensure that the developments are read in relation to districts they fall into. 

# Family LIHTC developments and public schools

![Map 1: family LIHTC developments and public schools in New Jersey](LIHTC%20and%20Public%20Schools%20NJ.png)

# Family LIHTC developments awarded school points and Number of schools in the School District

![Map 2: family LIHTC by award period and QAP school points, with number of schools per school district](LIHTC%20by%20School%20points%20and%20Schools%20in%20the%20district.png)

# How close are new developments to a school in their own district?

![Map 3: family LIHTC awarded 2018 or later and distance to a school in the same district](LIHTC%20by%20School%20distance.png)

| District group (2018 or later) | Districts |
|---|---|
| All developments within ½ mile of a same-district school | 19 |
| Some within ½ mile | 2 |
| None within ½ mile (all within ½–3 miles) | 29 |

# School-going population (18 year and below) below poverty level with LIHTC and Public schools 

![Map 4: Children (18 years or below) below poverty level with LIHTC and Public Schools](Child%Poverty%Levelpng)

| |  **Class**  | **Districts** |
|---|---|---|
| 0  | 0.0–4.2% | 207 |
| 1 | 4.2–10.5% | 150 |
| 2 | 10.5–19.8% | 79 |
| 3 | 19.8–33.5% | 55 |
| 4 | 33.5–68.9% | 18 |

# The schools near each development

**Interactive Map:**
[Open the map full screen](awarded_developments_and_school_performance.html).*

<iframe src="awarded_developments_and_school_performance.html" width="100%" height="650" style="border:1px solid #ddd;" title="Interactive map of family LIHTC developments and nearby schools"></iframe>

| Best same-district school within ½ mile | Developments |
|---|---|
| Above the state average in ELA and math | 14 |
| Above average in one subject | 2 |
| Only below-average schools | 26 |
| Nearby schools have no test data (K–2) | 5 |

# Data sources

- Family LIHTC awards and QAP scoring, 2015–2025: New Jersey Housing and Mortgage Finance Agency (NJHMFA), compiled and geocoded by the author.
- School performance, 2024-25: New Jersey Department of Education, School Performance Reports.
- Public school locations, 2024-25: New Jersey Department of Education, School Performance Reports.
- School district boundaries: U.S. Census Bureau school district boundaries (elementary, secondary and unified).
- County boundaries: NJGIN, 2021.
- Basemap: Esri World Topographic Map.
