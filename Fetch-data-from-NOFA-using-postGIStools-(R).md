[postGIStools](https://cran.r-project.org/web/packages/postGIStools/vignettes/postGIStools-vignette.html) are an extension to RPostgreSQL and offer access to the spatial data types and functions in PostGIS.

The following code snippet shows how to fetch spatial data from PostGIS into R.


    # Load library
    require(RPostgreSQL)
    require(postGIStools)

    # Define driver
    drv<-dbDriver("PostgreSQL")
    # Define database connection
    con<-dbConnect(drv,dbname="nofa",user="usermname",
    password="password",host="serveraddress")

    # Define SQL query
    name<-"SELECT * FROM temporary.kautokeino_lakes"

    # Send query to database
    rs<- get_postgis_query (con,name)

    ##Quick summary look at the data
    summary(rs)

    # Clear and close connection
    dbDisconnect(con)


See also [vignette on cran](https://cran.r-project.org/web/packages/postGIStools/vignettes/postGIStools-vignette.html)
