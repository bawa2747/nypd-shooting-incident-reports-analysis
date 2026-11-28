# NYPD Shooting Incident Reports Analysis 
Exploratory data analysis of 2006-2024 NYPD Shooting Incident Reports sourced from the data.gov website. In this report, I explored patterns in the shooting/homicide incidents over time, the age and race demographics of the shooting/homicide victims, and victim demographic factors that are significant predictors of a homicide in a shooting incident. Exploring the data, I aimed to gain insight into: 

1. Do we see an overall trend in shooting/homicide incidents over time?

2. Which demographic group(s) were most affected by shootings and homicides?

3. Which demographic factors are significant predictors of a shooting incident resulting in homicide?

## Key Findings
- Annual shootings fell about 52% from 2006-2018, then doubled in 2020 before declining 42% from a 2021 peak by 2024.
- Homicides followed the same trend as the total number of shootings, suggesting the 2020 spike reflected a period of increased violence overall rather than a change in how incidents were reported.
- Data shown by the heat maps and tables indicate Black victims account for the largest share of victims, being 70.82% of all shooting victims and 69.44% of homicide victims. 
- Logistic regression model found victims aged 65+ had 3.4x the odds of a fatal outcome compared with victims under 18, with odds rising steadily across age groups.
  
## Methods

**Libraries used:** 
- tidyverse
- lubridate
- dplyr
- knitr
- tidymodels

**Workflow:**
- Data cleaning: selected relevant variables to three self-proposed research questions, converted categorical variables to factors, and removed unknown values (under 0.5% of the data).
- Deduplicated incidents by incident key to avoid overcounting incidents.
- Created visualizations of total shooting incidents vs. homicide incidents over time, victim demographics by borough, and logistic regression's predicted fatality probabilities compared with observed proportions in the test set.
- Built a binomial logistic regression model that was trained and evaluated on a train/test data split to find which analyzed variables (victim's race, age group, location) are statistically significant predictors of a fatal shooting incident.

## Files 
- `nypd-shooting-incident-analysis.Rmd`: source code and full analysis
- `nypd-shooting-incident-analysis.pdf`: knitted R Markdown report with visualizations

## Data Source
[NYPD Shooting Incident Data (Historic)](https://catalog.data.gov/dataset/archived_nypd-shooting-incident-data-historic), published by data.cityofnewyork.us

Note: This data set has since been archived and replaced by separate shootings, victims, and offenders data sets. 

Direct CSV download used in the analysis: https://data.cityofnewyork.us/api/views/833y-fsy8/rows.csv?accessType=DOWNLOAD
