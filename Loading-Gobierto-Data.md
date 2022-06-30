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
bin/rails gobierto_budgets:elastic_search_schemas:manage:create
```

## Load Planned Budget data

Run the following commands in order to load all the available data for municipalities in Spain, including Budgets (planned and executed), Population, Debt, etc. 

Alternatively, you can load the data for single municipality or for a limited number of them. See how under the Load Local Data section below.

Note that loading all of the data can take a while:

```
# Load places
bin/rails gobierto_budgets:places:import

# Load population
bin/rails gobierto_data:data:load_population

# Load debt info
bin/rails gobierto_data:data:load_debt

# Load budgets
# Only run the following if you want to import all data available. 
# Alternatively, see later how to import data for one site only
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2022] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2021] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2020] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2019] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2018] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2017] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2016] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2014] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2013] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2012] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2011] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','economic',2010] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2022] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2021] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2020] &&
bin/rake gobierto_budgets:budgets:import['budgets-planned','budgets-forecast-v3','functional',2019] &&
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
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2022] && 
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2021] && 
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2020] && 
bin/rake gobierto_budgets:total_budget:import['budgets-forecast-v3',2019] && 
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
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2020] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2019] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2018] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2017] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2016] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2014] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2013] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2012] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2011] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','economic',2010] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2020] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2019] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2018] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2017] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2016] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2015] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2014] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2013] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2012] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2011] &&
bin/rake gobierto_budgets:budgets:import['budgets-executed','budgets-execution-v3','functional',2010]

# Load total aggregations for executed budgets
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2020] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2019] &&
bin/rake gobierto_budgets:total_budget:import['budgets-execution-v3',2018] &&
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