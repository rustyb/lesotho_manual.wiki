How to extract district of Thaba-Tseka

```sql
SELECT admin_level, name, way
FROM  planet_osm_polygon
WHERE admin_level = '5' and name = 'Thaba-Tseka District'
```

find primary and secondary roads in the district Thaba-Tseka
```sql
CREATE TABLE dis_roads AS (
SELECT highway, way
FROM planet_osm_line
WHERE highway in ('primary','secondary') AND ST_Intersects (way, (SELECT way
FROM  planet_osm_polygon
WHERE admin_level = '5' and name = 'Thaba-Tseka District'
)))
```
find all buildings in the district Thaba-Tseka
```sql
CREATE TABLE dis_buildings AS (
SELECT building, way 
FROM planet_osm_polygon
WHERE building is not null and ST_Intersects(way, (SELECT way
FROM  planet_osm_polygon
WHERE admin_level = '5' and name = 'Thaba-Tseka District'
)))
```

A faster way to do it!

```sql
CREATE TABLE dis_buildings AS (
SELECT building, way 
FROM planet_osm_polygon
WHERE building is not null and ST_Within(ST_Centroid(way), (SELECT way
FROM  planet_osm_polygon
WHERE admin_level = '5' and name = 'Thaba-Tseka District'
)))
```

Create a buffer
```sql
CREATE TABLE road_buffer AS (
SELECT highway, ST_Union (ST_Buffer (way,20))
FROM dis_roads
GROUP BY highway)
```

Run this to make the following run faster

```sql
CREATE INDEX dis_buildings_index ON dis_buildings USING GIST (way);
CREATE INDEX buffer_index ON road_buffer USING GIST (st_union);
```
buildings in the road reserve
```sql
CREATE TABLE b_in_reserve AS (
SELECT db.building, db.way, rb.highway
FROM dis_buildings as db,road_buffer as rb 
WHERE rb.highway in ('primary','secondary')AND (ST_Intersects (db.way, rb.st_union)))
```
The length of road in km
```sql
SELECT highway, sum (ST_Length(way))/1000 AS road_km
FROM dis_roads
GROUP BY highway
```

Number of buildings per KM of Road
```sql
SELECT highway, count(*)
FROM b_in_reserve
GROUP BY highway
```



| highway   | building     | count |
|-----------|--------------|-------|
| secondary | house        | 67    |
| primary   | house        | 28    |
| primary   | shed         | 1     |
| primary   | apartments   | 1     |
| secondary | residential  | 9     |
| primary   | commercial   | 5     |
| secondary | yes          | 58    |
| secondary | construction | 3     |
| primary   | yes          | 71    |
| primary   | construction | 5     |
| secondary | hut          | 57    |
| primary   | hut          | 33    |