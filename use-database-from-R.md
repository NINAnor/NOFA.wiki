NOFA from R quick guide
================
Anders G. Finstad, Kim Magnus Bærum

**Date:** 2017-02-15

This document gives a quick how-to intrdoction to access and read the NOFA database, hearafter NOFAdb, from R and format data to common formats using by most analyzes packages. Focus is on using the [dplyr](https://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html) and [tidyr](ftp://cran.r-project.org/pub/R/web/packages/tidyr/vignettes/tidy-data.html) packages for database connection, data retrival and structuring. Alternatives for connecting to a postgresSQL database are [RPostgreSQL](https://cran.r-project.org/web/packages/RPostgreSQL/index.html) or the [Rpostgres](https://github.com/rstats-db/RPostgres) (comming soon to CRAN..?). For interacting with spatial PostGIS layers you will need the package [rpostgis](https://cran.r-project.org/web/packages/rpostgis/index.html) (slow on larger quieries) or [rpostgisLT](https://cran.r-project.org/web/packages/rpostgisLT/index.html) (not tested).

The text assumes basic working knowlegde in R and a faint grasp of relational databases and SQL. Reading the general [vignett to dplyr](https://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html) and dplyr's [database vignett](https://cran.r-project.org/web/packages/dplyr/vignettes/databases.html) also helps if you'r not familar with this package before. The texts also assumes that you are briefly familiar with the structure and content of the NOFA database. There is a online visualization of the database awailable [here](http://folk.ntnu.no/vmzomdav/NOFA/) (credit to Marc Daverdin).

### Create db connection.

First you need to create a connection to the database. Here, this is done by the src\_postgres command from dplyr. The command takes as input the erver adress at which the database is located (host), database name (dbname), username and password. Note that we here also have added the main [schema](http://www.postgresqlforbeginners.com/2010/12/schema.html) of NOFA ("nofa") as the first place to start looking for table names. Technically this should not be neccesarry for the current set-up of the database, but added after better safe than sorry principles.

``` r
# replace "username" and "password" with your, well guess, username and password. 
library(dplyr)
nofa_db <- src_postgres(host="server_adress",dbname="nofa",
                              user="username",password="password", options="-c search_path=nofa")
```

Replace "server\_adress", "username" and "password" with appropriate.

dont' forget to disconnect from the database after you are finnished with your section (typical this is put at the bottom of the section of your script dealing with data import).

``` r
## disconnect
dbDisconnect(nofa_db$con)
```

One note before starting. If you are unlucky enough to be working on a windows machince, you will need to adjust the enconding. NB: does not work for all tables (e.g. waterBody). If so, re-set encoding before and after. This info is brougth to you after many hours of pain and blood from KMB, so be gratefull for all the misserable pain this saves you (or switch to linux).

``` r
# Run if on windows-machine, edundant from linux (for mac we don't know)
postgresqlpqExec(nofa_db$con, "SET client_encoding = 'windows-1252'")
```

You probably will awoid typing passwords and username into your analyses script this is likely to be circulated. Here is two alternatives.

First alternative is to create an interactive "pop-up". This reduce the need to circulate login-info for the database but still be able to circulate script to "everyone", a function that creates a pop-up to insert credentials for the NOFA-db is included. Please type the correct credentials in this "pop-up", the connection will not work otherwise. The output in the pop-up is stored in the object "credentials" that can be recirculated to the src\_postgres function. It's good practice to close the connection after you have run your script.

``` r
##
# a) creating input data object from db connection 
##
#install.packages("dplyr") # run if not installed 
#install.packages("RPostgreSQL") # run if not installed
#install.packages("tcltk") # run if not installed 
library(dplyr)
library(RPostgreSQL)
getLoginDetails <- function(){
  ## Based on code by Barry Rowlingson
  ## http://r.789695.n4.nabble.com/tkentry-that-exits-after-RETURN-tt854721.html#none
  require(tcltk)
  tt <- tktoplevel()
  tkwm.title(tt, "Get login details")
  User <- tclVar("User")
  Password <- tclVar("")
  entry.User <- tkentry(tt,width="20", textvariable=User)
  entry.Password <- tkentry(tt, width="20", show="*", 
                            textvariable=Password)
  tkgrid(tklabel(tt, text="Please enter login details for NOFA"))
  tkgrid(entry.User)
  tkgrid(entry.Password)
  
  OnOK <- function()
  { 
    tkdestroy(tt) 
  }
  OK.but <-tkbutton(tt,text=" OK ", command=OnOK)
  tkbind(entry.Password, "<Return>", OnOK)
  tkgrid(OK.but)
  tkfocus(tt)
  tkwait.window(tt)
  
  invisible(c(loginID=tclvalue(User), password=tclvalue(Password)))
}
credentials <- getLoginDetails()

# use object "credentials"" in the db connection
# replace XXXXXXXXXXXXXXX with the server adress
nofa_db <- src_postgres(host="XXXXXXXXXXXXXXX",dbname="nofa",
                              user=credentials[1],password=credentials[2], options="-c search_path=nofa")

## Delete credentials for safety (so they not accedently are not stored in your R enviroment)
rm(credentials)

## disconnect
dbDisconnect(nofa_db$con)
```

Second alternative is to putt the database connection in a sepparate .R file, and source at need (source will run the R script in the file, put it in your working directory, or provide a full file path). Remember not to share this if you distribute or publish your scripts. You can use git.ignore etc. if your a GitHub fan. Remember, just because you're paranoid doesn't mean they aren't after you.

The file would simply contain the following:

``` r
psw <- "mypassword"
user <- "myusername"
server_adress <- "thecurrentserveradress"
cat('nofa_db <- src_postgres(host=server_adress,dbname="nofa",
                              user=user,password=pwd, options="-c search_path=nofa")')
```

Surce file the file, this will run the file containing the code above, if you named it "db\_connect.R"

``` r
source("db_connect.R")
```

Also, if you'r really working a lot against NOFAdb and frequently on a slow internet connection, you may consider setting up a copy on your own workstation. This works fine if you have enough disk space and it's easy to create a shell script that can be re-run for frequent updates, at least if you work on a linux machine (see e.g. <https://ntnu.box.com/shared/static/hj8e8hbwlcjct1hqdpwgohipz5l6rl17.sh>). Connecting to a local database is much as the same as above, exept "host=localhost", and the dbname may be different (I use "nofa\_local"). If your' local postgres installation is set up in the rigth way you will not need password or username either. Another option, that probably is a lot simpler, is to run your quiery script (see below) and store the output as dataframes or whatever as .Rdata

### Database structure

NOFA is structured along Darwin Core (DwC) classes, and for the main parts largely follows [DwC terms](http://rs.tdwg.org/dwc/terms/). The main tables of interest for analyses are:

-   **location:** location specific information. Each row correspond to an unique sampling location. This be a specific sampling place, or more commonly a sampling refferencing only "somewhere whitin a waterbody". In the latter case, this is indicated by the value "waterbody centroid" in the locationType field.
-   **event:** contains information of the sampling events. Each row correspond to an sampling event happening on a specific time and place. Main columns of interest are; dates (startDate and endDate), samplingProtocol (sampling method), sampleSize (the quantiy of the sampling, e.g. area of gillnets). Key collumn is eventID. Linked to location through locationID
-   **occurrence:** Each row is the result of the sampling described in the event table. This be the occurrence of a species, individuals or groups of individuals. For quantitative sampling data the columns organismCount and organismQuantity give the number and mass of individuals, or groups of individuals if data not have been recorded at individual level.

You can have a brief look at table names and structure through R.

``` r
# connect tot db
library(dplyr)
source("db_connect.R")


# list names of tables
src_tbls(nofa_db)

#look at the first rows of main tables
event <- tbl(nofa_db,"event") # register tabel as R object
data.frame(head(event)) # Note, the event table is quite large, do not load the whole table at once

occurrence <- tbl(nofa_db,"occurrence") 
data.frame(head(occurrence)) 

location <- tbl(nofa_db,"location") 
data.frame(head(location)) 
# Note the geom coloumn, which is postgis and is useless as plain text in R. Selecct this out first
# Note the use of pipes %>%, see dplyr vignett if unfamiliar
location <- tbl(nofa_db,"location") %>% select(-geom)
data.frame(head(location)) 

# Also note that you will get some error messages where R don't recognize the postgres 
# field types. e.g. UUID or geometrical. These fieldtypes are usually casted to character,
# but sometimes happily crash.

# lookup tables containing controlled vocabulary, taxa list etc are indicted by 
# starting on l_*. These are ususally small and can easily be loaded at once
l_taxa <- tbl(nofa_db,"l_taxon")
data.frame(l_taxa)

# view datasets
dataset <- tbl(nofa_db,"m_dataset") 
data.frame(dataset)

# NOTE, you can also use SQL directly However, note that you would need to 
# treat table and variable names with captial letters (camelcase style) in a special way. 
# PostgresSQL want's those in quotes (""), but with a twist when sendt from R.
l_locationType <- tbl(nofa_db,sql("select * from \"l_locationType\""))
data.frame(l_locationType)

# disconnect
dbDisconnect(nofa_db$con)
```

One note. Usually, you would probably use the dplyr syntax of select, filter and joins for almost everything. If you sometimes needs to send a sql quiry you could do this by the sql function. However, postgres wants variables and table names with capital letters such as the camel case style as used by DwC in quotes (""), and these can not be sendt directly but as (").

``` r
library(dplyr)
source("db_connect.R") # connect

l_locationType <- tbl(nofa_db,sql("select * from \"l_locationType\""))
data.frame(l_locationType)

dbDisconnect(nofa_db$con) # disconnect
```

### Get data

At last the usuefull part. First example, find all occurrences related to a specific location. Note that location is identified by various identifers. Firstly by the unique locationID, then by various national and non-national waterBodyIDs, and by names. Note that we have to get through the event table. I.e. First we need to find the events at a specific location, then the occurrences belonging to this event.

Note the nice feture with dplyr here that no data is actually loaded from the database until you call for it. It's all chuncked up and sendt as a final sql query at the end.

``` r
library(dplyr)
source("db_connect.R") # connect

# get data from jonsvatnet. Select on vatn_lnr (no_vatn_lnr=919). 
# Don't use names, they are usually duplicated somewhere. 

# join locations and events (filter on location first)
location <- tbl(nofa_db,"location") %>% filter(no_vatn_lnr==910)
event <- tbl(nofa_db,"event")
data_out <- left_join(location,event,by="locationID") 

# join with occurrences
occurrence <- tbl(nofa_db,"occurrence")
data_out <- left_join(data_out,occurrence,by="eventID")

# occurrence table uses taxaID, this is a bit cryptic (may change)
# Join with taxa table to find scientific or vernecular name
l_taxon <- tbl(nofa_db,"l_taxon") 
data_out <- left_join(data_out,l_taxon,by="taxonID")


# finally, you probably want to restrict the number of variables in your ouput through select
data_out <- select(data_out,scientificName,vernacularName,samplingProtocol,recordedBy,
                   dateStart,dateEnd)
data_out <- data.frame(data_out)

# For fun, or for learning some SQL, you can print the actuall SQL script sendt to 
# the database, and also give you performance diagnostics (NB: something in this 
# output may appear a bit cryptic, at least to me)
explain(data_out)

dbDisconnect(nofa_db$con) # disconnect 
```

You can create more compact scripts by using pipes (%&gt;%) to a larger extent. A couple of examples follow

``` r
library(dplyr)
library(RPostgreSQL)
source("db_connect.R") # connect

# "load" tabels that you will use
location <- tbl(nofa_db,"location") 
event <- tbl(nofa_db,"event")
occurrence <- tbl(nofa_db,"occurrence")
taxon <- tbl(nofa_db,"l_taxon")

# then join. Note, the order of tables are important
# when using left_join (see dplyr database vignett, or ?left_join)
data_out <- left_join(event,location,by="locationID")
data_out <- left_join(data_out,occurrence,by="eventID")
data_out <- left_join(data_out,taxon,by="taxonID")

# create table with all introduduced populations in Trondheim
library(knitr)
x <- data_out %>% filter(municipality=="Trondheim" & establishmentMeans=="introduced") %>% 
  select(no_vatn_lnr,waterBody,dateStart,dateEnd,samplingProtocol,scientificName) %>% head()
kable(x)
```

|  no\_vatn\_lnr| waterBody     | dateStart  | dateEnd    | samplingProtocol | scientificName     |
|--------------:|:--------------|:-----------|:-----------|:-----------------|:-------------------|
|          37305| Holstdammen   | 1898-07-01 | 1898-07-01 | questionaire     | Salmo trutta       |
|          37305| Holstdammen   | 1898-07-01 | 1898-07-01 | questionaire     | Salvelinus alpinus |
|          37315| Kongsåsvatnet | 1918-07-01 | 1918-07-01 | questionaire     | Salvelinus alpinus |
|          37316| Damvatnet     | 1898-07-01 | 1898-07-01 | questionaire     | Salmo trutta       |
|          37316| Damvatnet     | 1898-07-01 | 1898-07-01 | questionaire     | Salvelinus alpinus |
|          37350| Vintervatnet  | 1898-07-01 | 1898-07-01 | questionaire     | Salmo trutta       |

``` r
# plot pike populations, marked after establishementMenas (using ggplot2)
library(ggplot2)
x <- data_out %>% filter(scientificName=="Esox lucius") %>% 
  select(no_vatn_lnr,locationID,decimalLongitude,decimalLatitude,
         dateStart,dateEnd,samplingProtocol,establishmentMeans)
x <- data.frame(x) # ggplot2 does not like data of class tbl_postgres, convert to data.frame
ggplot(x) + aes(decimalLongitude,decimalLatitude,establishmentMeans) + geom_point(aes(colour=establishmentMeans))+ ggtitle("Pike") + borders(database = "world", regions = c("Norway","Sweden","Finland"), fill = NA, colour = "grey50",xlim=c(0,35),ylim=c(55,73)) + xlab("") + ylab("") 
```

![](NOFA_R_quickguide_files/figure-markdown_github/get_data_pipes,-1.png)

``` r
dbDisconnect(nofa_db$con) # disconnect 
```

    ## [1] TRUE
