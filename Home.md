This is PSRC's implementation of populationsim. For full documentation visit the [primary populationsim repository](https://github.com/RSGInc/populationsim)

This wiki documents the usage of populationsim to create synthetic populations for use in [Soundcast](https://github.com/psrc/soundcast) and [Urbansim](https://github.com/psrc/urbansim) at PSRC.

# Synthetic Population 2017
ACS and PUMS data is available for 2017 and will be used as the basis for a synthetic population until updates can be made for a 2018 population. The following instructions describe the process to update a synthetic population using populationsim. 

## Prepare PUMS Seed Data
The Census conducts a rolling survey of household and persons through the PUMS. These detailed individual records are the "seed" data that is replicated to hit control totals at various geographies. PUMS data is available at the scale of a PUMA, which is a geography that often includes multiple Census tracts. To prepare PUMS data as an input for populationsim:
* [Download the latest **5-year ACS** data](https://www.census.gov/programs-surveys/acs/data/pums.html)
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
Control totals should be created at the smallest level of geography available. These values are used to determine how much seed samples should be added to match the known aggregate household/population makeup of a specific area. Control totals are generated from Census 5-year ACS data, and compiled using the [census_getter](https://github.com/psrc/census_getter) tool, which uses a code framework similar to populationsim. 

## Run populationsim
To run populationsim for PSRC application, navigate to the `psrc' subidrectory and run `python run_populationsim.py`. This will build the synthetic person and household files

## Adjust for Population Targets
In early testing, results easily matched household totals by block group, but were often not matching person totals, likely due to large average household sizes in the category of HHSIZE >= 7. Initial results for 2017 populations, for instance, showed a difference of about 50,000 (~1% difference). The script [**balance_pop.py**](https://github.com/psrc/populationsim/blob/master/psrc/balance_pop.py) corrects for this, as a post-process after intial synthetic populations & households are produced. For each block group, persons are either added or removed from the largest households until the target ACS population is reached. 

One person is removed or added to each household, for however many records are missing/needed for a block group. For instance, if 15 people are needed for one block group, the top 15 largest households (from the initial synthetic household file) are selected as a clone/removal pool. Within that pool of 15 unique households, 15 persons are randomly removed from each, so that the new total of the synethtic population will equal the target. This script does not descriminate on who is selected, so it is possible this procedure should be cleaned up to ensure a household head is not removed. 

After removing persons from households, the synthetic household is updated with a newly calculated household size and snythetic population records are updated. These adjusted numbers should match the exact ACS targets for both households and persons. Initial testing indicated very little shift to marginal distribution matches after this adjustment. 