# Load Municipal data for Spain

The instructions below will help you load all or part of the local budget data for municipalities in Spain. See the datasets section at the bottom if you want to figure out where the data comes from

## Before you start

Before you get started, you must ensure:

- Elastic Search is installed and running,
- the `elastic_url` key within the secrets.yml file is pointing to it. 

## Load the Source Data into a relational database

This sounds hard but isn't. Just download the [gobierto-budgets-data repo](https://github.com/PopulateTools/gobierto-budgets-data) and follow the instructions on the [README file](https://github.com/PopulateTools/gobierto-budgets-data/blob/master/README.md)

## Create schemas

The following commands will create the required schemas in Elastic Search so that the data can be imported:

```
bin/rake gobierto_budgets:budgets:create
bin/rake gobierto_budgets:total_budget:create
bin/rake gobierto_budgets:places:create
bin/rake gobierto_budgets:debt:create
bin/rake gobierto_budgets:population:create
```

## Load Planned Budget data

Run the following commands in order to load all the available data for municipalities in Spain, including Budgets (planned and executed), Population, Debt, etc. 

Alternatively, you can load the data for single municipality or for a limited number of them. See how under the Load Local Data section below.

Note that loading all of the data can take a while:

```
# Load places
bin/rake gobierto_budgets:places:import

# Load population
bin/rake gobierto_budgets:population:import[2017,'db/data/population/2017.px'] &&
bin/rake gobierto_budgets:population:import[2016,'db/data/population/2016.px'] &&
bin/rake gobierto_budgets:population:import[2015,'db/data/population/2015.px'] &&
bin/rake gobierto_budgets:population:import[2014,'db/data/population/2014.px'] &&
bin/rake gobierto_budgets:population:import[2013,'db/data/population/2013.px'] &&
bin/rake gobierto_budgets:population:import[2012,'db/data/population/2012.px'] &&
bin/rake gobierto_budgets:population:import[2011,'db/data/population/2011.px'] &&
bin/rake gobierto_budgets:population:import[2010,'db/data/population/2011.px']

# Load debt info
bin/rake gobierto_budgets:debt:import[2016,'db/data/debt/debt-2016.csv'] &&
bin/rake gobierto_budgets:debt:import[2015,'db/data/debt/debt-2015.csv'] &&
bin/rake gobierto_budgets:debt:import[2014,'db/data/debt/debt-2014.csv'] &&
bin/rake gobierto_budgets:debt:import[2013,'db/data/debt/debt-2013.csv'] &&
bin/rake gobierto_budgets:debt:import[2012,'db/data/debt/debt-2012.csv'] &&
bin/rake gobierto_budgets:debt:import[2011,'db/data/debt/debt-2011.csv'] &&
bin/rake gobierto_budgets:debt:import[2010,'db/data/debt/debt-2010.csv']

# Load budgets
# Only run the following if you want to import all data available. 
# Alternatively, see later how to import data for one site only
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2018] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2017] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2016] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2014] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2013] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2012] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2011] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2010] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2018] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2017] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2016] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2014] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2013] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2012] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2011] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2010]

# Load total aggregations
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2018] && 
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2017] && 
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2016] && 
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2015] && 
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2014] &&
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2013] &&
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2012] &&
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2011] &&
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2010]

# Load executed budgets
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2017] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2016] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2014] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2013] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2012] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2011] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2010] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2017] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2016] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2014] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2013] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2012] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2011] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2010]

# Load total aggregations for executed budgets
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2017] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2016] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2015] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2014] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2013] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2012] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2011] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2010]
```

## Load data for selected municipalities

In case you want to load only the data from a municipality, province or autonomous region, in the
tasks that load the budgets or the total aggregations you can use an argument to declare which
region you want to import the data from. There are three different arguments:

- `place_id`. Example: `bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2015] place_id=28079`
- `province_id`. Example: `bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2015] province_id=1`
- `autonomous_region_id`. Example: `bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2015] autonomous_region_id=1`

Note that even if you load only data for one or some municipalities, you will still have to load categories, places and population.

You can find the different Place IDs in the following tables:

- [places IDs](https://github.com/PopulateTools/ine-places/blob/master/lib/ine/places/data/places.csv)
- [provinces IDs](https://github.com/PopulateTools/ine-places/blob/master/lib/ine/places/data/provinces.csv)
- [autonomous regions IDs](https://github.com/PopulateTools/ine-places/blob/master/lib/ine/places/data/autonomous_regions.csv)

## Datasets

- Debt: http://www.minhap.gob.es/es-ES/Areas%20Tematicas/Administracion%20Electronica/OVEELL/Paginas/DeudaViva.aspx
- Population: http://www.ine.es/inebmenu/mnu_cifraspob.htm