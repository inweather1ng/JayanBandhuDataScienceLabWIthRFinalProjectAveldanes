# JayanBandhuDataScienceLabWIthRFinalProjectAveldanes
Overview:

This repository contains an exploratory data analysis and predictive modeling workflow in R examining average annual precipitation (avg_annual_precip) across U.S. cities using the TidyTuesday cities dataset. The analysis evaluates geographic and climatic predictors—including elevation, distance to coast, longitude, latitude, wind, and Köppen climate classifications—through correlation analysis, linear and log-transformed regressions, multiple linear regression, and a random forest model.

Research Questions
Primary Question: Which geographic or weather variable serves as the strongest predictor of average annual precipitation across U.S. cities?

Secondary Questions: How do distance from the coast and elevation relate to precipitation levels, and do cities at higher elevations receive more or less precipitation?

Dataset
Source: TidyTuesday (2022-12-20 dataset, cities.csv)

Key Variables Examined: avg_annual_precip, wind, elevation, distance_to_coast, lat, lon, and koppen (Köppen climate classification).

Data Cleaning and Extraction
Records missing values in avg_annual_precip (10 missing) or wind (8 missing) are removed prior to modeling. Because at most 18 rows out of 236 are affected, complete-case filtering for these variables is retained.
