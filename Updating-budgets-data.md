Twice per year the MHAP updates the budgets data:

- 1st of July, publishes this year planned budget and previous year execution
- 1st of Feb, publishes this year execution

These are the steps to follow:

1. Update http://github.com/PopulateTools/gobierto-budgets-data with the new SQL files obtained from the Access
2. Update [this page](https://github.com/PopulateTools/gobierto/wiki/Loading-Gobierto-Data) with new years data
3. Deploy `gobierto-budgets-data` to staging and production
4. Load the data into staging and production following [this page](https://github.com/PopulateTools/gobierto/wiki/Loading-Gobierto-Data) indications
5. Enable the new year in the comparator repository. Example of [PR](https://github.com/PopulateTools/gobierto-comparador-presupuestos/pull/60)
6. Enable the new year in Gobierto. Example of PRs (sorry, it should have been just one PR) [1](https://github.com/PopulateTools/gobierto/pull/1746) and [2](https://github.com/PopulateTools/gobierto/pull/1744)
7. Load datata into Carto:
  - Go to `data01`
  - Execute `bundle exec rake gobierto_budgets:carto:export_planned_budgets`
  - Execute `bundle exec rake gobierto_budgets:carto:export_main_indicators`
  - Load the generated files of the year in Carto