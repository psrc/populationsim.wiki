This is PSRC's implementation of populationsim. For full documentation visit the [primary populationsim repository] (https://github.com/RSGInc/populationsim)

This wiki documents the usage of populationsim to create synthetic populations for use in (Soundcast)[https://github.com/psrc/soundcast] and (Urbansim)[https://github.com/psrc/urbansim] at PSRC.

# Sythetic Population 2017
As of late 2018, Census data is not completely available for year 2017. Until this data is available, test runs of population synthesis are being conducted to test/build the code for generating a new population input for PSRC models. The steps below should be followed to generate a population as data becomes available. 

## Prepare PUMS Seed Data
The Census conducts a rolling survey of household and persons through the PUMS. These detailed individual records are the "seed" data that is replicated to hit control totals at various geographies. PUMS data is available at the scale of a PUMA, which is a geography that often includes multiple Census tracts. To prepare PUMS data as an input for populationsim:
* (Download the latest **5-year ACS** data)[https://www.census.gov/programs-surveys/acs/data/pums.html]
    * From CSV format, download both:
        * Washington Population Records
        * Washington Housing Unit Records
* Add a household/person ID field to each dataset (each record is unique, so generate a new column index starting at 1). The field SERIALNO should be unique for each household, but it can be problematic, so generate a new field "hhnum" for the household data. 
* Filter for households only within the region, with GIS or a lookup of PUMAs within the region. 
* Join the household data to the person data using the SERIALNO field. 
* Save these files in a location that will be used by populationsim (e.g, `R:\SyntheticPopulation_2018\populationsim_inputs\data`):
    * seed_households.csv
    * seed_persons.csv

This same directory should contain a file `geo_cross_walk.csv` that defines the relationship between `block_group_id` and `PUMA`. An additional column for `region` is also used, with 1 indicating its location in the PSRC region. Since we already filtered the data previously, this column is redundant, but still included for now. 

## Prepare Control Totals
Control totals should be created at the smallest level of geography available. These values are used to determine how much seed samples should be added to match the known aggregate household/population makeup of a specific area. Control totals are generated from Census 5-year ACS data, and compiled using the (census_getter)[https://github.com/psrc/census_getter] tool, which uses a code framework similar to populationsim. 