Start QGIS and right click on the PostGIS symbol in the browser window. A window for entering connection details will pop-up.

![](https://github.com/NINAnor/NOFA/blob/master/wiki/figs/qgis_connect_1.png)

![](https://github.com/NINAnor/NOFA/blob/master/wiki/figs/qgis_connect_2b.png)

Click on “new” connection and enter connections details (written below) in the pop-up window. 

Remember to use the appropriate account depending upon what you want to do. If you are reading this quick-start guide, it probably means that you are only going to look at the content of the database, or make a map. Please contact Anders Finstad or Stefan Blumentrath for appropriate credentials to log in. 


* **Name**: NOFA (or whatever you want the db to be displayed as in QGIS, this is only for naming the view internally in QGIS)
* **Host**: [the address to the server] 
* **Database**: nofa
* **Username**: [your username]
* **Password**: [your password]

Click the on “list also tables without geometries if you want to display and read tables without geographic information. If your primary purpose is to have a visual look at the geographic distribution of data, you probably don’t want that. 

QGIS will now in the browser panel display the tables of the database. Click OK and you can then add the layers to QGIS as you would with any other local stored other layer from the browser window in QGIS. You are probably after one of the pre-made views of the database that aggregate info into different tables to a spatial enabled view (see below). WARNING! Some of the tables are very large (e.g. the location or the lake table). It is recommended that you use one of the appropriate views for displaying or map data. 

Occurrence views (displays maps of where different species have been found, with multiple observations being aggregated into one point). These are named “view_occurrence_*” with “view_occurrence_all” displays all species, “view_occurrence_pike” displays only pike observations etc… (to be implemented for all species). Note that where there are multiple occurrences, datasets etc. The fields referring to dates, datasets occurrences are displayed as a pipe (|) separated list. 

### Problems and Solutions

It might not instantly possible to load a view, because a "FeatureID" has to be chosen. See this [answer](https://gis.stackexchange.com/questions/25699/how-to-make-a-spatial-view-in-postgis-and-add-it-as-a-layer-in-qgis/25756#25756).
