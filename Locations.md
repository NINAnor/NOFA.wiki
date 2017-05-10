With locations in this instance we mean sampling location. Each location is linked to a waterbody (lake / stream / other waterbody). Each waterbody can contain several locations. Typically, thise would be of different types of sampling locations. The different types are defined in the field "locationType". E.g. locationType='waterbody centroid' will mean that this locations refer to the whole waterbody as the sampling station, typically used in cases of species observations from interviews or questionnaires.  

Each locations in uniquely identified with its locationID (type UUID). In addition to defining the location type, and providing a link between observations and respective  waterbody geometries and associated environmental information, the location table also contains some convenience information such as waterbody name(s), decimal longitude and latitude coordinates, county, municipality and waterbody identifiers.  

Waterbody identifiers include: 
* no_vatn_lnr: Norwegian waterbody ID "vatn_lnr" as assigned by NVE
* se_sjoid: Swedish waterbody ID "SJOID" as assigned by SMHI
* se_lake_id: Swedish waterbody ID "lake_id" as used in the PIKE database
* fi_nro: Finish waterbody ID "nro" as used in http://rajapinnat.ymparisto.fi/api/jarvirajapinta/1.0/odata/Jarvi
* ebint: Integer waterbody ID "ebint" as used by the ECCO/BIWA project

The location table can be viewed [online as a google fusion table](https://www.google.com/fusiontables/DataSource?docid=18UQKJLShNbSo8KNIjJad3rsrf5ON55zSn0vDq21I). Here, you can search and filter on location type and other characteristics as well as browse through online maps. 