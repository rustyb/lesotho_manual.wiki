How to extract district of Thaba-Tseka

```sql
SELECT admin_level, name, way
FROM  planet_osm_polygon
WHERE admin_level = '5' and name = 'Thaba-Tseka District'
```