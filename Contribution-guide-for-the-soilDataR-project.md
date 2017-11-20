This wiki will describe the basic templates for the data ingestion, QA/QC protocol, and output scripts for the soilDataR project hosted by the International Soil Carbon Network.

## Input file format
Current examples cover flat text files or Excel sheets. These files fall into two formats
- horizontal tales where entries are by row (common)
- vertical tables where entries are by columns (rare)

Multiple tables within data sets are linked via identifies such as site names, profile name, or study name.

For example if there are three tables one with study information

col1 |col2
-----------|-------------
study name | Rural urban divide 
author name| Mary Null
institute  | Money Pot

one field site information 

site_name | latitude | longitude | date | biome
----------|----------|-----------|------|--------------
Super secret site | 45.65 | -69.65 | 2012-07-21 | aquatic
Town square | 40.75 | -73.98 | 2000-01-01 | urban

and a second with layer information.

site_name | profile_name | soil org C | soil org C (sigma) | soil org C (unit) | soil org C (method) | bulk density (g cm-3) | pH | time on shelf (yrs)
---------- |-------------|-----|-----------|----------|------------|------|----|-------
Super secret site | sediment_10 | 0.3 | 1.2 | g cm-3 | lab method 4 | 1  | 7 | 0
Super secret site | sediment_30 | 0.1 | 2 | g cm-3 | lab method 4 | 1.02 | 3 | 0
Super secret site | sediment_10 | 0.3 | 1.2 | mg cm-3 | lab method 6 | 0.5  | 7 | 10


## Internal data representation

There are five data tables represented internally. Information about the original study and data providers is stored in *study*, the location and other notes about the sample site are in *field*, information about any treatments applied to the sample are in *treatment*, information about the measurements taken are in *measurement*, and finally the values of those measurements are in *sample*. 

Following our initial example above we would expect the following dataframes:

*study*

dataset_name | curator_name | curator_organization
-------------|--------------| --------------------
Rural urban divide | Mary Null | Money Pot 

*field*

fieldID | site_name | lat | lon | observation_date | biome | profile_name 
--------|--|----------|-----------|------|-------|--------------
1 | Super secret site | 45.65 | -69.65 | 2012-07-21 | aquatic | sediment_10
2 | Super secret site | 45.65 | -69.65 | 2012-07-21 | aquatic | sediment_30
3 | Town square | 40.75 | -73.98 | 2000-01-01 | urban | NA

*treatment*

treatmentID | method
------------|-------
1           | left on shelf for (yrs):10

*measurement*

measureID | var | method | unit
----------|-----|--------|-----
1         | soc | lab method 4 | g cm-3
2         | soc | lab method 6 | mg cm-3
3         | bd_sample | NA     | g cm-3
4         | pH   | NA      | NA

*sample*

 fieldID | treatmentID | measureID | value | sigma 
---------|-------------|-----------|-------|-------
 1       | NA          | 1         | 0.3   | 1.2   
 2       |  NA         | 1         |  0.1  | 2 
 1       | 1           | 2         |   0.3 | 1.2 
 1       | NA          | 3         | 1  | NA
 2       | NA          | 3         |1.02 | NA
 1       | 1           | 3         | 0.5  | NA
 1       | NA          | 4         | 7 | NA
 2       | NA          | 4         |3 | NA
 1       | 1           | 4         | 7  | NA

## Data set keys

One option for converting the input files to the internal data frames is a unique script. 
However much of the conversion is route so a genetic keyed template function *soilDataR::processDataTemplet* is provided. 
This function requires a key that links the input files to the internal data representation. 
The key must be a data frame with the original headers (*header*), what variable those headers refer to (*var*), what data frame that variable is in (*dataframe*), what class the variable is (*class*), what type of data is in that header file (*type*), and what unit is in the column if it's not a reference (*unit*)
Our example case would look something like this:

header | var| dataframe| class| type | unit
-------|----|----------|------|------|----
study name | dataset_name | study | factor |NA | NA
author name| curator_name | study | factor |NA | NA
institute  |curator_organization | study | factor | NA | NA
site_name | site_name | field | factor |NA |NA
profile_name | profile_name | field | factor |NA |NA
latitude | lat | field | numeric |NA |NA
longitude | lon | field | numeric |NA |NA
date | observation_date | field | factor | NA | NA
biome | biome| field | factor | NA | NA
soil org C | soc | sample | numeric | value | NA
soil org C (sigma) | soc | sample | numeric | sigma | NA
soil org C (unit) | soc | sample | factor | unit | NA
soil org C (method) | soc | sample | character | method | NA
bulk density (g cm-3) | bd_sample | sample | numeric | value | g cm-3
pH | pH | sample | numeric | value | NA
time on shelf (yrs) | treatment | treatment | character | method | NA