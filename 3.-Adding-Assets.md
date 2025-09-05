## Overview

I developed a system that queries the CO-OPs API to get real-time data from Port Townsend, WA.  The url is:

```python
    url = 'https://api.tidesandcurrents.noaa.gov/api/prod/datagetter?'\
        'date=today&station=9444900&'\
        'product=water_level&datum=MLLW&time_zone=gmt&units=english&'\
        'application=DataAPI_Sample&format=json'
```

The data goes directly into a local DuckDB database stored in `/data/staging`. The location of the database is defined in `.env`

Another asset makes a new table with renamed columns, and modifies the data quality flags slightly. Then a plot is made that color codes the water level according to the error codes. Most of the erroneous points are because of scatter in the original data before the average to 6 minutes.
<img width="833" height="873" alt="port_townsand" src="https://github.com/user-attachments/assets/f3a8382a-0acf-4b8a-a61f-74cdfaeed0e1" />

## Set-up

I set-up the assets and the DuckDB resource with

```bash
% dg scaffold defs dagster.asset assets/water_level.p
% dg scaffold defs dagster.resources resources.py
% dg scaffold defs dagster.asset assets/plots.py
```

The DuckDB resource is flat-out copied from the [dagster-essentials](https://courses.dagster.io/courses/take/dagster-essentials/multimedia/48101858-setting-up-a-database-resource) module.

One thing I don't like is that using the code based on the dagster-essentials course, the table is created new every time the code is run, so I will not be retaining any previous data - only the current day.


## Checking

I can check the resulting database using python in the terminal (and clear out the dups):

```python
import duckdb
conn = duckdb.connect("data/staging/data.duckdb")
pt_df = conn.execute("SELECT * FROM pt_townsand_clean").fetch_df()
df = pt_df.drop_duplicates(ignore_index=True)
conn.execute("CREATE OR REPLACE TABLE pt_townsand_clean AS SELECT * FROM df")
```

Or using the `duckdb` CLI (installed with `brew`):

```bash
% brew install duckdb
% duckdb data/staging/data.duckdb
DuckDB v1.3.2 (Ossivalis) 0b83e5d2f6
Enter ".help" for usage hints.
D show all tables;
D select * from pt_townsand_clean;
D select distinct * from pt_townsand_clean order by datetime;
```

Or using DBeaver Community (`brew install --cask dbeaver-community`, but I also accidentally downloaded a version that costs money from https://dbeaver.com/download/lite/)

- open DBeaver
- open a connection to the DuckDB file by clicking the (plug +) icon. Had to download the driver for DuckDB but it knew which automatically.
- navigate to the table and there is the data in a spreadsheet looking thing
- for queries, click `sql` to open a new command window and execute commands like `select * from pt_townsand_clean where value between 8 and 9 order by datetime desc;`

## Fine-tune

I got the last record in the clean table and then filtered the incoming data to only records after that time. This should stop duplicate records.

``` python
last_time = conn.execute("select datetime from pt_townsand_clean order by datetime desc limit 1;").fetchone()[0]
```

`fetchone` returns the query result as a tuple. `fetchmany` returns a list of tuples.  So you have to use an index to get the actual value.

