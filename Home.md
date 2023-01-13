Welcome to the svalbard_data wiki!

# Introduction
Functions and scripts to process the data gathered in the Svalbard Archipelago during the CNR-INM missions in 2017 and 2018.
In 2018 the robotic setup included the robot PROTEUS, hovering just under the surface of the water, and the sensor conglomerate, MPDACS, which behaved most times as a profiling CTD, lowered by a ship.

## Description of Functions
The functions included in this repository are 
- process_var_new.m  --> treating datasets collected by instruments which behaved similarly to a CTD lowered from a ship. This function identifies the number of downcasts and upcasts, extracts downcasts only, averages data over one meter and removes spikes with respect to the median value of the profile.
- process_float.m --> treating datasets collected by instruments which behaved similarly to a drifter. This function removes the outliers, average data points over one meter depth or over one second, output processed matrix

## Description of Scripts
- read_polish.m --> read the single variables contained in the raw file for PROTEUS dataset
- read_polish_mpdacs*yymmddHHMMSS*.m --> read the single variables contained in the raw file for MPDACS dataset
- process_*yymmddHHMMSS*.m --> call the processing function for each measured variable
 
# Glossary
- PROTEUS \- Portable RObotic TEchnology for Unmanned Survey
- MPDACS  \- Multi Purpose Data Acquisition Control System
- CTD probe \- Conductivity Temperature Depth probe