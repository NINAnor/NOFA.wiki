Information about the access rights and license are found in the m_dataset table. Hence, all access rights, usage of data are assigned on the data set level. 

The two main columns/terms containing this information is [accessRights](http://tdwg.github.io/dwc/terms/index.htm#dcterms:accessRights) and [license](http://tdwg.github.io/dwc/terms/index.htm#dcterms:license). 

**accessRights** contains in general three levels: 
* **privat:** Should not be used in any circumstance without prior contact with the person(s) listed under rightsHolder. righsHolder should in this instance contain information on named individuals alongside their institutional affiliation. Note that data containing sensitive information, such as personal information or exact location of red-listed species not is/should be put in NOFA. 
* **public:** Available for public use. For terms of use see licence, and potentially [informationWitheld](http://tdwg.github.io/dwc/terms/index.htm#informationWithheld) or [dataGeneralizations](http://tdwg.github.io/dwc/terms/index.htm#dataGeneralizations) for potential information disclosed. 
* **restrictions:** Data with some restrictions. Please contact persons(s) listed under [recordedBy](http://tdwg.github.io/dwc/terms/index.htm#recordedBy) for further information. 

**license** should be one of three, listed with full URL to legal document: 
* CC-BY 4.0 (or other CC-BY version): https://creativecommons.org/licenses/by/4.0/legalcode
* CC-0 https://creativecommons.org/publicdomain/zero/1.0/legalcode
* NLOD (Norsk Offentlig Lisens)