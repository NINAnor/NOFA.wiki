## Lake catchments and derived measures
The table **catchments.lake_catchments** contains pre-computed delineated catchments for 274791 lakes throughout Fennoscandia, along with [CORINE land-cover](https://www.eea.europa.eu/publications/COR0-landcover) summary, NDVI (gimms 3g 4km) and run-off and temperature. The basis for the catchment deliniation are lake geometries found in **environmental.ecco_biwa_lakes_v_0_1** and currently identified by the 'ebint' lake identifier, which will need to be matched to waterbodyID on case-to-case basis.   

## Water chemistry
The table **environmental.north_euro_lake_surv_1995** contains water chemistry data from the [Nordic Lake Survey 1995](http://brage.bibsys.no/xmlui/bitstream/handle/11250/209342/3645_200dpi.pdf?sequence=2). Lake identifiers are 'ebint', and based upon spatial matching of coordinates from original dataset to **environmental.ecco_biwa_lakes_v_0_1**. See https://github.com/biogeochemistry/BIWA_tools/tree/master/primary_data_preparation

## Bathymetric maps and estimations

## Climate
The table **environmental."location_EuroLST_BioClim"** containing original EuroLST data projected to UTM Zone 33N (EPSG: 25833) and sampled at location points. The relevant script is located here:
https://github.com/NINAnor/invafish/tree/master/nofa/pointsample_EuroLST.sh'

