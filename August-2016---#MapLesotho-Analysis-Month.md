
# MapLesotho Analysis Month

**Contents**
- [Phase 1: Areas](#phase-1-areas)

We love to find, examine and pour over statistics measuring the mapping effort for **#MapLesotho**. But,.. let's not forget the main aim, which is to support evidence driven Spatial Planning by providing loads of Spatial Data that exists in openstreetmap because of #MapLesotho. All the mapping data is of little use unless a large number of people in Lesotho know how to extract it and use it.

**The purpose of this competition is to create a profile of an area of your choice in Lesotho. The best profile will take up an issue and quantify how big the problem is, and possibly how big the solution(s) need to be.**

## The Rules / Deadlines
- Form a team of maximum 3 people.
   - Teams must be added to this wiki before **8th August 2016**.
   - Teams can be formed from within, or combining districts/city.

   - ****QN Analysis Kombat****
      * Fifiqn
      * MontshyQN
      * Stanley Makhanya

   - ****TT/LSPP Analysis Team****
      * Lipalesa Sebilo
      * Pheello Ramotubei
      * Khahliso Maphathe

   - ****Lioli Analysis Team****
      * Mahali Matsepe-Khalane aka NickyQN
      * Mzwandile Thokoane aka nuts2001
      * Seitebatso Mohlatsa eponymous
  - ****De_Queen's👑 Analysis Team****
      * Tshedy Thobei 
      * Lineo Mothae 

_>>>>>>>>>>ADD MORE TEAMS HERE BEFORE 2300 on MONDAY THE 8th AUG<<<<<<<<<<_



- There must be a minimum of 3 teams. 
- Deadline for submissions is **31st August 2016 @ 23h00 UTC**.
- All steps to perform the analysis must be documented and repeatable by MafomeB.
    - **This should take the form of a github repository (which should contain the SQL queries, spreadsheets and documentation written in Markdown files)**

## Area Requirements
You should try to select a geographic area that is neither too small nor too large. I would suggest you pick a Large Town and it's hinterland. Use administrative boundaries if that makes sense for you. If you are feeling ambitious you can choose your entire district.

## Minimum Profile requirements
At a bare minimum we need to know certain information. In a real world situation this will be the background data you must gather before performing a detailed planning study.

- A location map showing the extent of the chosen area.
- The size of the area you have selected.
- Estimated population (provide method and assumptions made to work this out)
- **Road lengths**: both total and by classification (should try to map onto the actual Lesotho roads classification)
- **Buildings**: the total number and the breakdown of the different types.
- **Building Density**: we ain't going to fuss, show us the relative density per square KM of your chosen area whatever that may be, or the landuse zones within that area
- **Land uses**: the quantum of each type of land use. ([At a minimum must be the same as land use map legend](http://maplesotho.cbroderick.me/mapl/#8/-29.610/27.753))
- Length of roads within and outside built up areas. (document assumptions made as to what defines built up area)

Following this initial basic profile you must also document what you feel are the:
- main planning issues for your chosen area.
- Then you must rank them in order of priority
- Finally you should suggest ways in which data from OSM could help support solving these issues, selecting one issue for a longer discussion

## Other requirements
- You must detail what day you extracted your OSM data, if you have a link to the exact file.
- You should do your best to make the whole process repeatable.
- You should think of this as the preparatory work for you to use as a workshop to teach your colleagues. The winning team will have 1 day during our next visit to train people on how to make a profile.
- Bonus points if you can figure out how to create a web map to show some of your analysis.
- At a minimum a number of PDF maps must be prepared using QGIS.

## Sporting conduct
- Anybody alleging unfair conduct will be DISQUALIFIED
- The prize will be shared, a final determination of the award of the prize will be made by the beardies

# Final Comments
This will not be easy, it's going to be hard. It will hurt your head. But it will be totally worth it.

There will be a prize but MafomeB isn't allowed say what that prize is just yet. The prize has to be used in some way to help #MapLesotho

The following people have "advanced skills" and may not team up together: Mats'eliso Thobei, Seitebatso Mohlatsa, Tsholo Tsholo Khoanyane, Mpaleng Oliphant and Refiloe Semethe. APPs who attended training were shown the fundamentals of this sort of work: these people may form any part of any other team.

## Resources
- [Geofabrik Lesotho Downloads](http://download.geofabrik.de/africa/lesotho.html)
- [OSM QA Tiles](https://osmlab.github.io/osm-qa-tiles/country.html) - tiled versions of OSM data very useful for analysis
- [Github Help](https://help.github.com/)
- [The MapLesotho Wiki](https://github.com/rustyb/lesotho_manual/wiki/)
- [Various QGIS Tutorials](http://www.qgistutorials.com/en/index.html)

## Learning
- [CodeAcademy - SQL Course (FREE 3 hours)](https://www.codecademy.com/learn/learn-sql)
- [Learn SQL Course (FREE 3 hours)](https://www.codeschool.com/courses/try-sql) - requires internet.
- [Introduction to SQL and PostGIS in CartoDB](https://gist.github.com/ohasselblad/721c7de3cff591635257) - good for seeing queries and their results.

---

# Phase 1: Areas

Each team must insert a link to a geojson file outlining the boundary of the area they will survey.
- it must be a geojson file stored on github (set up a team repository, all members must be made collaborators / upload to gist.github.com)
- must be of geometry type Polygon / MultiPolygon
- Using coordinates in the projection: EPSG4326/WGS84
- the feature must include the following attributes:
- **Dealine for response is Wednesday 10th @ 23h00 UTC**
- Fill in the links below the code snippet.
```json
{
	"name": "Area name",
	"area": "Area in hectares of chosen area",
	"centre_point": "centroid point of the polygon should be an array = [Lng, Lat]",
	"perimeter": "The perimeter of the shape in metres. Should be a number",
	"team": "Name of the team using this area"
}
```

- Liolli Team -> [Area Map](https://gist.github.com/Nuts2001/1fbccb60d8579f7f68ff98b8ded556f9)

---

# Phase 2: Extract your area from OSM data

1. Download a extract of openstreemap from geofabrik (look on the wiki to find out how).
2. Write in new file in your respective repositories the commands required to extract the OSM file into a Postgres database. No need to include the download just the link and the date of the link.
3. Using the polygon of your area, extract every osm feature (line, point, area) to seperate tables covering just your study area. (possible help [here](http://rustyb.github.io/lesotho_manual/update/2015/02/19/extract-your-district.html), [here](http://www.postgis.org/docs/ST_GeomFromGeoJSON.html) and [here](http://gis.stackexchange.com/questions/178853/checking-if-point-is-inside-a-geojson-polygon-using-postgis)....
4. Now that you have tables extracted, i need to know the following about your area:
  - How many buildings
  - length of all roads
  - count and area of each type of landuse.

**Deadline Friday 19th August 23h00 GMT.** (Questions will only be answered via slack at https://maplesotho.slack.com/messages/analysis/)