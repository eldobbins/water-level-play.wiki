
This repo represents the capstone project for Dagster University's [Dagster Essentials](https://courses.dagster.io/courses/take/dagster-essentials/multimedia/48234956-capstone-project). The remit is to:

1. Create a data pipeline using assets
2. Try out one of [Dagster’s supported integrations](https://docs.dagster.io/integrations) like dbt, Fivetran, or Airbyte
3. Include a resource that connects to a data source or storage
    
    i. We provide out-of-the-box connections to most popular cloud data warehouses. However, you can turn [any Python connection or object into a resource](https://docs.dagster.io/concepts/resources#using-bare-python-objects-as-resources).

    ii. If you aren’t going to use company data, you can continue using DuckDB.

4. Perform some transformations on the data, either using cloud compute or in-memory computations.
    
    i. If you’re interested in using dbt, check out [our dbt integration](https://docs.dagster.io/integrations/dbt/reference#loading-dbt-models-from-a-dbt-project)!

5. Partition your assets and try backfilling historical data
6. Make a report using the data


I've chosen to pull water level data from the CO-OPs API and do some stuff with that.
