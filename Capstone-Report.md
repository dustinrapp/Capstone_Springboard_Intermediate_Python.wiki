# Utilizing Meteorological Data with Supervised Learning to Predict Snowfall at Ski Resort
**By Dustin Rapp**  
**for partial fulfillment of requirements for Springboard's Certificate in Intermediate Data Science: Python**

--  
--  

## Introduction
***
Complex terrain in mountainous areas often make predicting snowfall difficult with prognostic weather models - especially on specific slopes or mountainsides where extremely localized air flows may complicate such forecasts.  With accurate snow forecasts, ski resorts can optimize their snowfall making, grooming, and snow removal operations if given advance notice. An accurate snowfall forecast, even for a small segment of the mountain may assist a ski resort's operation.  The goal of this study is to get a glimpse into the potential of utilizing a ordinary linear systems model with freely available surface and meteorological data to predict snowfall on a slope at Copper Mountain Ski Resort in Colorado.  Copper Mountain Ski Resort may be especially interested in such a predictive model because of the unique access to government funded meteorological data being recorded near or onsite to their resort.  


![](https://github.com/dustinrapp/Capstone_Springboard_Intermediate_Python/blob/master/temp/SNWD_12hrSNOWFALL_2005.png)

## Data
The Copper Mountain ski resort is unique as there is an official SNOTEL National Resources Conservation Service monitoring station the north slope of Copper Mountain, where many popular ski runs are located. SNOTEL is an telemtry automated system of snowpack and related climate sensors in the Western United States. In addition to reporting hourly snowfall amounts, it also records temperature.  The Copper Mountain ski resort is also unique it that it has an official Automated Weather Observing System (AWOS) which monitors a suite of hourly variables near the top of Copper Mountain.  Additionaly, a National Weather Services Automated Surface Observing Station (ASOS) is located in Leadville, CO approximately 30 km to the northwest of Copper Mountain.  These three stations give a comprehensive meteorological dataset of surface variables.   Table 1-1 gives a listing of all surface level meteorological variables by station. Hourly data for each station was downloaded for years 2005-2017 for each station.  Data sources for each station are found in **Table 2**.  


A map showing the Copper Mountain SNOTEL site and the meteorological sites used in this assessment is shown in **Figure 1**  
  
**Insert Figure 1 - Map of Locations**  
  
![KXLV](https://github.com/dustinrapp/Capstone_Springboard_Intermediate_Python/tree/master/Projects/milestone_capstone_figs/KLXV.png)


**Table 1 - Meteorological Variables by Station[^foo].**  
  
| SNOTEL        | LXV ASOS       | KCCU AWOS      |        
|     :---:     |     :---:      |       ---:     |
| Temperature   | Temperature    | Temperature    |
| Snow Depth    | Dewpoint       | Dewpoint       |
|               | Wind Speed     | Wind Speed     |  
|               | Wind Direction | Wind Direction | 
|               | Cloud Cover    | Cloud Cover    | 

**Table 2 - Sources of Meteorological Data.** 

| Station | Data Source                                                           |
|-------- |---------------------------------------------------------------------- |
|  SNOTEL | National Resources Conservation Service (www.NRCS.gov)                |   
|LXV ASOS | National Climatitic Data Center - ISHD Lite format (www.NCDC.gov)          |
|KCCU AWOS| National Climatitic Data Center (ISHD format) (www.NCDC.gov)          |

## Data Wrangling and Cleaning

Hourly surface data from each station was organized into timeseries dataframes with UTM timestamps and inspected.  The NRCS dataset was in local time and was tranlated to UTM. Values in the Integrated Surface Hourly Data (ISHD) format did require some manipulation (e.g. divided by 10) to get values into typical units. Missing values (e.g. 9999 values) were tranlated to NaN values as well.  Missing data was linearly interpolated for time periods where 3 hours or less of data was missing.  The data was then plotted to see if there were any anomalous values.

Some anomalous data was observed in the SNOTEL snow depth data.  OBviously anomalous readings (e.g. spikes in some of the snow depth data) were removed as well as extreme negative values.  

As the snowdepth  data only includes snow depth data, snowfall was caluclated based on changes in snowdepth. Due to the sensitivity of the SNOTEL snow depth measurement to extrenal forces (e.g. debris, air pressure), snow depth data from the SNOTEL site appeared noisy for smaller snowstorms (i.e. less then 3 inches). To minimize the small scale pertubations, 12 hour snowfall totals were estimated at 00:00 UTC and 12:00 UTC and only 12-hr snowfall events where greater then or equal to 3 inches occurred were calculated.  

A table showing the total number of snowfall events, along with mean and max snowfall for each year is found in **Table 3**.  A timeseries plot showing the snowdepth, along with these snowfall events is found in **Figure 2**.

**Table 3  Statistics on Snowfall Events To be Used in Analysis
|   Year |   Number 12hr Snowfall Events >=3" |      Mean |   Max |
|--------|-----------------------------------|-----------|-------|
|   2006 |                                25 |   4.8     |  11   |
|   2007 |                                28 |   3.96429 |   6.5 |
|   2008 |                                27 |   4.46296 |   8   |
|   2009 |                                27 |   4.25309 |  13   |
|   2010 |                                29 |   4.60345 |   9   |
|   2011 |                                 0 | nan       | nan   |
|   2012 |                                14 |   5.14286 |  10   |
|   2013 |                                32 |   4.2875  |  12   |
|   2015 |                                24 |   4.125   |   8   |
|   2016 |                                31 |   4.93548 |  16   |
|   2017 |                                26 |   4.61538 |  16   |

**Insert Figure 2  Timeseries of snow depth and snowfall events**  
 
![alt text](https://github.com/dustinrapp/Capstone_Springboard_Intermediate_Python/tree/master/Projects/milestone_capstone_figs/snowdepth_snowfall.png)


## Linear Regression Analysis  

To assess prediction potential for each variable for a Ordinary Least Squares model, a linear regresssion analysis was performed on each dataset.  For each potential variable, data was plotted against snowfall amounts which would occur over the next 12 hours.    Slope, standard error, R square values, along with p values were calculated for all variables.  A table showing results from this analysis are shown in **Table 3**.  Note that the variables with the best predictive capabilities are dewpoint, KCCU Wind Speed, and pressure changes. While the R values are not noteably high (all are less then 0.2), p values for dewpoint, 12-hr pressure change are less then 0.05, indicating that there may be some predictive skill with an OLS model.

|                                                |   Slope |   Std Error |   R Value |   P-value |   % Missing |
|------------------------------------------------|---------|-------------|-----------|-----------|-------------|
| KCCU Temperature                               |   0.01  |       0.033 |     0.063 |     0.277 |       0     |
| KCCU Temperature                               |   0.012 |       0.033 |     0.067 |     0.31  |       0.228 |
| KCCU Dewpoint                                  |   0.017 |       0.033 |     0.166 |     0.012 |       0.228 |
| KCCU Wind Direction                            |   0.024 |       0.002 |     0.042 |     0.528 |       0.248 |
| KCCU Wind Speed                                |   0.03  |       0.037 |     0.128 |     0.055 |       0.248 |
| KCCU Cloud Cover                               |  -0.077 |       0.09  |     0.151 |     0.107 |       0.614 |
| SNOTEL Temperature                             |  -0.015 |       0.033 |     0.063 |     0.277 |       0     |
| KLXV Temperature                               |  -0.006 |       0.026 |     0.063 |     0.276 |       0     |
| KLXV Dewpoint                                  |  -0.007 |       0.032 |     0.132 |     0.023 |       0     |
| KLXV Pressure                                  |  -0.001 |       0.016 |    -0.045 |     0.443 |       0.003 |
| KLXV Wind Direction                            |  -0.007 |       0.001 |    -0.061 |     0.296 |       0     |
| KLXV Wind Speed                                |   0.002 |       0.055 |     0.002 |     0.975 |       0     |
| KLXV Cloud Cover                               |   0.007 |       0.059 |     0.123 |     0.137 |       0.5   |
| KLXV 12hr Pressure Change                      |  -0.051 |       0.024 |    -0.121 |     0.037 |       0.003 |



## Ordinary Least Squares (OLS) Analysis  
Utilizing the statsmodel api with the meteorological datasets, the OLS function was utilized to determine best fit parameters for a OLS model.  To train the model, the last 10 years (2008-2017) of the meteorological datasets were used.  The first two years of meteorological data (2006-2007) was used as the test test  set.  Two different analyses were performed - one only utilizing surface meteorological variables, and the other utilizing both upper air and surface variables.  A forward stepwise approach was used using the adjusted R squared value as the metric to determine the best combination of coefficient. To perform forward stepwise iternations,  model was first fitted containing a single predictors.  Predictors are then added to the model, one at the time. The adjusted R squared value is calcuated at each step, and the variable that gave the greatest additional improvement to the fit is added to the model.  At the end of the steps, the combination of predictors which gave the highest predictive value to the model will have been found.

It was observed that instability in the model arose whenver variables with low data capture wer
## OLS analysis using near field surface meteorological variables.
  

##  OLS analysis using near field surface meteorological + upper air variables  

