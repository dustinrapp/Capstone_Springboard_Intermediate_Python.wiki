# Utilitzing Meteorological Data with Supervised Learning to Predict Snowfall at Ski Resort
**By Dustin Rapp**  
**for partial fulfillment of requirements for Springboard's Certificate in Intermediate Data Science: Python**

--  
--  

## Introduction
***
Complex terrain in mountainous areas often make predicting snowfall difficult with prognostic weather models - especially on specific slopes or mountainsides where extremely localized air flows may complicate such forecasts.  With accurate snow forecasts, ski resorts can optimize their snowfall making, grooming, and snow removal operations if given advance notice. An accurate snowfall forecast, even for a small segment of the mountain may assist a ski resort's operation.  The goal of this study is to get a glimpse into the potential of utilizing a ordinary linear systems model with freely available surface and meteorological data to predict snowfall on a slope at Copper Mountain Ski Resort in Colorado.  A map showing the Copper Mountain SNOTEL site and the meteorological sites used in this assessment is shown in **Figure 1**  
  
**Insert Figure 1**  
  


![](https://github.com/dustinrapp/Capstone_Springboard_Intermediate_Python/blob/master/temp/SNWD_12hrSNOWFALL_2005.png)

## Data
The Copper Mountain ski resort is unique as there is an official SNOTEL National Resources Conservation Services  station  the east slope of Copper Mountain, where many popular ski runs are located. SNOTEL is an telemtry automated system of snowpack and related climate sensors in the Western United States. In addition to reporting hourly snowfall amounts, it also records temperature.  The Copper Mountain ski resort is also unique it that it has an official Automated Weather Observing System (AWOS) which monitors a suite of hourly variables near the top of Copper Mountain.  Additionaly, a National Weather Services Automated Surface Observing Station (ASOS) is located in Leadville, CO approximately 30 km to the northwest of Copper Mountain.  These threee stations give a comprehensive meteorological dataset of surface variables.   Table 1-1 gives a listing of all surface level meteorological variables by station.


## Data Wrangling and Cleaning

Hourly data for each station was downloaded for years 2005-2017 for each station. Data Capture for each snow season is found in **Table 1**. Data sources for each station are found in **Table 2**.  Hourly surface data from each station was organized into timeseries dataframes with UTM timestamps an inspected. Any anomalous readings were discarded.  Missing data up to three hours was interpolated.  Due to the sensitivity of the SNOTEL snow depth measurement to extrenal forces (e.g. debris, air pressure), snow depth data from the SNOTEL site appeared noisy for smaller snowstorms (i.e. less then 3 inches). To minimize the small scale pertubations, 12 hour snowfall totals were estimated at 00:00 UTC and 12:00 UTC and only 12-hr snowfall events where greater then or equal to 3 inches occurred were utilized.



**Table 1 - Available Meteorological Variables by Station**  
  
  
| SNOTEL       | LXV ASOS      | KJGT Upper AIR|
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |  




**Table 2 - Data Source**  
  
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |  
  

A box plot showing snowfall statistics and number of snowfall events >=3"  for each yearis shown **Figure 2** below.  

**Insert Figure 2**  
  


## Linear Regression Analysis  

To assess prediction potential for each variable for a Ordinary Least Squares model, a linear regresssion model was performed on each dataset.  an assesment of R square values, along with p values were made for all variables.  A table showing results from this analysis are shown in **Table 3**.  Note that the variables with the best fits are dewpoint, 

## OLS analysis using near field surface meteorological variables  

##  OLS analysis using near field surface meteorological + upper air variables  

