### Goal
We sometimes need to import a "shapefile" in GeoJSON format to create a table containing geometric shapes.  The idea is to import the GeoJSON file into a table that has one row per feature (i.e., shape), along with possible meta data about the shape, then convert the GeoJSON shape column into a Postgres GIS geometry data type that can be consumed by PostGres queries. The initial example of this is importing Los Angeles City Neighborhood Council boundary data into a neighborhood table that can be used by the application.

### Steps
Find a source of GeoJSON data. For the LA Neighborhood Council Boundaries, we can download the data from the [Los Angeles GeoHub](https://geohub.lacity.org/datasets/neighborhood-council-boundaries-2018/explore?location=34.174197%2C-118.428632%2C10.91) Just choose the GeoJSON Download button.
Open the downloaded file with a text editor and edit it to get it in a newline-delimited list of JSON-formatted objects corresponding to the features and save the result to a file in a directory where you can access it from your terminal (e.g., Git bash on Windows).
Open a psql connection to the database where you want to import the data. For example
```
psql -h localhost -U postgres -d food -p 5434 
```
(Then enter the password pgpass when prompted)
to open a connection to a local postgres instance.
Create a table called temp with a single column named data with data type jsonb:
```
food=# create table temp(data jsonb);
CREATE TABLE
food=#
```

Copy the data from the table you created earlier into the new table:
```
food=# \COPY temp(data) FROM ncdata.geojson;
COPY 99
food=#
```
The returned number will indicate how many rows were imported.


