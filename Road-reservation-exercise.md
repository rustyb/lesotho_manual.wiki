How to extract district of Thaba-Tseka

```sql
SELECT admin_level, name, way
FROM  planet_osm_polygon
WHERE admin_level = '5' and name = 'Thaba-Tseka District'
```

find all roads in the district Thaba-Tseka
```sql
SELECT highway, way
FROM planet_osm_line
WHERE highway in ('primary','secondary') AND ST_Intersects (way, (SELECT way
FROM  planet_osm_polygon
WHERE admin_level = '5' and name = 'Thaba-Tseka District'
)))
```