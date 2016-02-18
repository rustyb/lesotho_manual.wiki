## Scenario 1 A huge rain is coming. Evacuation estimate.

**You know a large storm is come and gone, the water is coming from the mountains. Mohale and all other dams are full and they’ve to release all the water.** The Lesotho Defence Forces have requested your help in providing an estimate of those effected and who would need to be evacuated. **A state of emergency has been called!**

You need to find all the rivers + streams + drains. (Select the right tags using wiki docs)

The army has asked you to help **INSERT DISTRICT** by estimating the number of people and buidlings needing evacuation.

- 50m spatial distance from each stream
- 200m from rivers.

You must identify the buildings in each zone each evacuation zone.

Estimate people based on building count. Think about What is your average household size? 2.2 - could this be used 
for to estimate the number of people?



Could you estimate based on the fact that almost all bridges would be cut off where would the areas most likely be cut off from the rest of the Lesotho?

Can you Identify the number of buildings that could be washed away, aka those within 15m of rivers only?

<hr>

> Write the explanation of the procedure and the results into this wiki.

find all waterways in lesotho
```sql
CREATE TABLE les_waterways AS (
SELECT waterway,way
FROM planet_osm_line
WHERE waterway in ('river', 'stream'))

```
find all the building in lesotho
```sql
CREATE TABLE les_buildings AS (
SELECT building, way
FROM planet_osm_polygon
WHERE building is not NULL)
```

Create a buffer of each of the rivers and streams from the waterways table.

```sql
create table river_buffers as (
	select waterway, 
			st_buffer(way, 
					CASE WHEN waterway = 'river' THEN 200 
					WHEN waterway = 'stream' THEN 50 END,
					5) as buffer_way
	from les_waterways where ST_length(way) > 1000
);
```
* help for the above http://gis.stackexchange.com/questions/133958/use-st-buffer-with-a-conditional-distance-based-on-an-attribute

Find which reservation does each building fall into for evacuation purposes:

```sql
CREATE INDEX buffer_index ON river_buffers USING GIST (buffer_way);
create table in_reserve1 as 
	(select pl.building, pl.way, rb.waterway 
		from planet_osm_polygon as pl, 
			 river_buffers1 as rb
		where ST_intersects(pl.way, rb.st_buffer) and 
		building is not null
);
```


Count how many buildings in each buffer are located in each district:

```sql
SELECT 	rs.waterway, ds.name, count(*)
from 	in_reserve1 as rs, 
	planet_osm_polygon as ds
where 	admin_level = '5' AND ST_intersects(rs.way, ds.way) 
group by ds.name, rs.waterway
```

## Results

| building count | district               | affected by   | Total People |
|-------|------------------------|--------|--------------|
| 1373  | Berea District         | river  | 5492         |
| 699   | Berea District         | stream | 2796         |
| 2110  | Butha-Buthe District   | river  | 8440         |
| 1407  | Butha-Buthe District   | stream | 5628         |
| 3377  | Leribe District        | river  | 13508        |
| 2350  | Leribe District        | stream | 9400         |
| 713   | Mafeteng District      | river  | 2852         |
| 411   | Mafeteng District      | stream | 1644         |
| 2148  | Maseru District        | river  | 8592         |
| 1418  | Maseru District        | stream | 5672         |
| 802   | Mohale's Hoek District | river  | 3208         |
| 764   | Mohale's Hoek District | stream | 3056         |
| 1612  | Mokhotlong District    | river  | 6448         |
| 1394  | Mokhotlong District    | stream | 5576         |
| 1646  | Qacha's Nek District   | river  | 6584         |
| 646   | Qacha's Nek District   | stream | 2584         |
| 1797  | Quthing District       | river  | 7188         |
| 896   | Quthing District       | stream | 3584         |
| 2240  | Thaba-Tseka District   | river  | 8960         |
| 1930  | Thaba-Tseka District   | stream | 7720         |