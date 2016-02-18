## STEP ONE
1. Create new folder in your 'local disk' and name it 'osm';

2. Make sure you have your computer connected to wifi;

3. You first open 'http://www.geofabrik.de/' in that window you open 

    1. **'Data'**, in Data window you open *'download server'*, then 
    2. **'Downloads'** window will pop-up and you open 'http://download.geofabrik.de',
    3.  'OpenStreetMap Data Extracts' will appear and you open **'Africa'** under the sub-region
    4.  In Africa sub-region you look for 'Lesotho' and click on it and 
    5.  In Lesotho window you open '**lesotho-latest.osm.pbf**' and that file will be downloaded into your downloads folder,
    6. You then copy that file into your '**osm**' folder in your local disk (C Drive);

4.  Open your start menu and type cmd.exe
     1. 'Command prompt window' will come and you type:
     2. ```cd C:\osm``` and press **'enter'**. Next you should type the following

```
osm2pgsql -c -d lesotho -H localhost -U postgres -P 5432 -S default.style 
         --extra-attributes (the file you downloaded into your local disk) 

```
**OR**
```
osm2pgsql -c -d lesotho -H localhost -U    
         postgres -P 5433 -S default.style --extra-attributes (the file you downloaded into your local disk)
```

## Next Steps

5. The command will run and when it finishes, you open your (Postgres Admin III) on your start menu, its icon is    
   elephant's  head labelled (pgAdmin III)

6. pgAdmin III window will open and in 'object browser', you open one of the two, 'PostGIS(localhost:5432) or PostgreSQL     
   9.5(localhost:5433)'. There will be a need to set up the password, you will use that password every time you open the 
   pgAdmin III.

7. Having entered your password the Database will appear under the localhost you opened in the step above, Lesotho data  
   base with a red cross will appear below the 'Database', you then open that Lesotho database and you look for schemas in 
   the Lesotho database and open the schemas, if you open schemas you will see 'tables' in the list that will appear.

8. In the same pgAdmin III window, at its top you will see an yellow icon with a magnifying class on it, written 'SQL'. 
   You open that icon and a query window will open and in SQL editor column you write your query and create tables. Having      
   created tables, you open your QGIS (Quantum GIS) and add the tables        
