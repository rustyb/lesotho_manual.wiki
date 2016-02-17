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
create a buffer of waterways
```sql
CREATE TABLE river_buffer15 AS (
SELECT waterway, ST_Buffer (way, 15)
FROM Les_waterways
WHERE waterway = 'river' )
```
* help for the above http://gis.stackexchange.com/questions/133958/use-st-buffer-with-a-conditional-distance-based-
on-an-attribute

create buffers for stream and river
```sql
CREATE TABLE river_stream_buffer AS (
SELECT waterway, ST_Union (ST_Buffer (way, CASE WHEN waterway = 'river' THEN 200 WHEN waterway = 'stream' THEN 50 END))
FROM les_waterways
```
IF YOU WANT THE QUERY TO RUN REALLY FAST
```sql
DROP INDEX IF EXISTS buffer_index;
CREATE INDEX les_waterways_index ON les_waterways USING GIST (way);
CREATE INDEX buffer_index ON les_waterways USING GIST (way);
```
find all buildings in the zone
```sql
SELECT lb.building, lb.way, rsb.waterway
FROM les_buildings as lb, river_stream_buffer as rsb
WHERE rsb.waterway in ('river', 'stream') AND (ST_Intersects (lb.building, lb.way ))
```

