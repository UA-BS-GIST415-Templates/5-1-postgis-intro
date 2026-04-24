# Assignment: Introduction to PostGIS
## Worth: 40 Points

## Overview

PostGIS turns PostgreSQL into a full-featured spatial database. This matters for GIS professionals because it means you can answer complex spatial questions — "how many subway stations are within walking distance of each neighborhood?" — using SQL that runs against millions of records in seconds, without loading data into a desktop GIS application.

In this assignment you will work through a PostGIS workshop using New York City open data, writing SQL queries that answer real geographic questions. You will work through Sections 1–14 of the workshop (skipping Section 3, since PostGIS is already installed via Docker), then answer 19 questions based on the exercises.

## Prerequisites

- Docker Desktop running with a PostGIS container that has a **host volume** configured (from Assignment 5-0)
- PgAdmin 4 installed and connected to your PostGIS container
- The `gist415` Docker network created (see Setup below)

## Deliverables

Submit a Pull Request from a branch named `postgis` → `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `answers.md` | 38 pts (2 pts each) | Answers to all 19 questions |
| Pull Request | 2 pts | PR from `postgis` → `master`, not merged |

---

## Setup

### Create the gist415 Docker Network

In order to run multiple Docker containers that can communicate with each other (PostGIS + the import tool), we need a shared Docker network:

```
docker network create gist415
```

If you get an error saying the network already exists, that is fine — it means you created it in a previous assignment.

### Start PostGIS on the gist415 Network

Stop any existing PostGIS containers, then start a fresh one connected to the network. Replace `$DATA_DIR` with the actual path to your data directory from Assignment 5-0:

```
docker run -d \
  -p 25432:5432 \
  -e POSTGRES_PASSWORD=postgres \
  -v $DATA_DIR/postgres_data/data:/var/lib/postgresql/data \
  --network gist415 \
  --name postgis \
  postgis/postgis
```

The `--network gist415` flag connects this container to the shared network. The `--name postgis` flag sets the container's hostname on that network — other containers will use `postgis` as the hostname to connect to this database.

### Download the NYC Workshop Data

Download the NYC PostGIS workshop dataset. Contact your instructor for the current download link, or download directly from the PostGIS workshop GitHub repository:

```
https://github.com/ua-gist-open-source/postgis-workshops
```

The data directory you need is `postgis-intro/data/`. Download and unzip it somewhere on your computer. **Do not save it inside your PostGIS volume directory.**

Note the path to your unzipped data directory — you will need it in the import commands below. In the examples, this is referred to as `$DATA_PATH` (e.g., `C:/Users/yourname/Downloads/postgis-workshop/data` on Windows).

### Create the NYC Database

In PgAdmin, expand your connection → right-click `Databases` → `Create` → `Database`. Name it `nyc`. Once created, connect to it, open the Query Tool, and run:

```sql
CREATE EXTENSION postgis;
```

This enables the PostGIS spatial functions in your new database.

### Import the NYC Shapefiles

PostGIS includes a tool called `shp2pgsql` that converts shapefiles to SQL. Since PostGIS is running in Docker (not installed locally), we use a temporary container to run this tool and pipe its output directly into the database.

Run the following commands from your terminal. Replace `$DATA_PATH` with the actual path to your unzipped NYC data directory:

```
docker run --network gist415 \
  -v $DATA_PATH:/data \
  --entrypoint sh postgis/postgis \
  -c "shp2pgsql -s 26918 -c -g geom /data/nyc_census_blocks.shp public.nyc_census_blocks | psql -h postgis -U postgres -d nyc"

docker run --network gist415 \
  -v $DATA_PATH:/data \
  --entrypoint sh postgis/postgis \
  -c "shp2pgsql -s 26918 -c -g geom /data/nyc_homicides.shp public.nyc_homicides | psql -h postgis -U postgres -d nyc"

docker run --network gist415 \
  -v $DATA_PATH:/data \
  --entrypoint sh postgis/postgis \
  -c "shp2pgsql -s 26918 -c -g geom /data/nyc_neighborhoods.shp public.nyc_neighborhoods | psql -h postgis -U postgres -d nyc"

docker run --network gist415 \
  -v $DATA_PATH:/data \
  --entrypoint sh postgis/postgis \
  -c "shp2pgsql -s 26918 -c -g geom /data/nyc_streets.shp public.nyc_streets | psql -h postgis -U postgres -d nyc"

docker run --network gist415 \
  -v $DATA_PATH:/data \
  --entrypoint sh postgis/postgis \
  -c "shp2pgsql -s 26918 -c -g geom /data/nyc_subway_stations.shp public.nyc_subway_stations | psql -h postgis -U postgres -d nyc"
```

**How this works:** Each command launches a temporary `postgis/postgis` container, mounts your data directory, and runs a shell command that:
1. Calls `shp2pgsql` to convert the shapefile to SQL
2. Pipes (`|`) the SQL output into `psql`, which executes it against the `nyc` database running in the named `postgis` container on the `gist415` network

If you accidentally run a command twice, you will see `ERROR: relation already exists`. That is fine — just scroll up to confirm the first run succeeded.

---

## Exercises

Work through the PostGIS workshop at:

**[ua-gist-open-source.github.io/postgis-workshops/postgis-intro/](https://ua-gist-open-source.github.io/postgis-workshops/postgis-intro/)**

Start with Section 1 (Welcome). Skip Section 3 (Installation — already done via Docker). Work through Section 14 (Spatial Joins Exercises).

Use the **Query Tool** in PgAdmin to write and execute SQL. Copy your answers (the SQL results, not just the queries) into `answers.md`.

---

### Section 6 — About NYC Workshop Data
Read this section. It describes the tables and attributes you will be querying.

### Section 7 — Simple SQL
Work through this section. It covers SELECT, WHERE, ORDER BY, and aggregate functions.

### Section 8 — Simple SQL Exercises

**Answer these questions:**

1. What is the *Asian* population of the City of New York?
2. What is the population of *Manhattan*?
3. For each borough, what percentage of the population is *Black*?

### Section 9 — Geometries
Work through this section. It introduces PostGIS geometry types and functions like `ST_Area`, `ST_Length`, `ST_AsGeoJSON`, and `ST_NumGeometries`.

### Section 10 — Geometry Exercises

**Answer these questions:**

4. What is the area of the *New Brighton* neighborhood?
5. What is the area of the *Bronx* in acres?
6. How many census blocks in New York City do *NOT* have a hole in them?
7. What is the total length of streets (in *miles*) in New York City?
8. How long is *5th Ave*?
9. What is the JSON representation of the boundary of *Soho*?
10. How many polygons are in the *Coney Island* multipolygon?
11. What are the 5 *longest roads* in NYC?

### Section 11 — Spatial Relationships
Work through this section. It introduces `ST_Intersects`, `ST_Distance`, `ST_DWithin`, and related functions.

### Section 12 — Spatial Relationships Exercises

**Answer these questions:**

12. What is the geometry value for the street named *S Oxford St*?
13. What neighborhood and borough is *S Oxford St* in?
14. What streets does *S Oxford St* join with?
15. Approximately how many people live on (within 50 meters of) *S Oxford St*?

### Section 13 — Spatial Joins
Work through this section. It covers joining tables spatially using `ST_Intersects` and `ST_Within`.

### Section 14 — Spatial Joins Exercises

**Answer these questions:**

16. What subway stations are in *East Village*? What subway route are they on?
17. What are all the neighborhoods served by the *4 train*?
18. How many people live in the *Financial District*?
19. What are the population densities (people / km²) of *East Village* and *West Village*?

---

## Submission

1. Add your completed `answers.md` to a branch named `postgis`
2. Commit: `Add PostGIS intro answers`
3. Push and open a Pull Request from `postgis` → `master`
4. Do NOT merge — leave the PR open for instructor review

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `shp2pgsql` import fails with "connection refused" | Make sure your PostGIS container is running with `--name postgis` and `--network gist415` |
| `ERROR: relation already exists` | You already imported this table. Either drop it first with `DROP TABLE public.nyc_census_blocks;` or skip the import for that table |
| PgAdmin shows empty database | Make sure you ran `CREATE EXTENSION postgis;` in the `nyc` database (not `postgres`) before importing |
| `psql: error: connection to server at "postgis" failed` | The `--network gist415` flag is missing from either the database container or the import container. Recreate both with the flag |
| SQL function not found (e.g., `ST_Area`) | The PostGIS extension is not enabled. Run `CREATE EXTENSION postgis;` in your target database |
