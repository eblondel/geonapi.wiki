# geonapi - R Interface to GeoNetwork API


R Interface to GeoNetwork API – Allows to perform programmatically from R CRUD operations (Create, Read, Update, Delete)  on GeoNetwork metadata.


***

If you wish to sponsor geosapi, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com)

Many thanks to the following organizations that have provided fundings for strenghtening the ``geosapi`` package:

<a href="http://www.fao.org/fileadmin/templates/family-farming-decade/images/FAO-IFAD-Logos/FAO-Logo-EN.svg"><img height=200 width=200 src="http://www.fao.org/fileadmin/templates/family-farming-decade/images/FAO-IFAD-Logos/FAO-Logo-EN.svg"></a>


***

**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Credits**](#package_credits)<br/>
[**4. User guide**](#user_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.1 Installation](#install_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.2 Connect to GeoNetwork API](#GNManager)<br/>
&nbsp;&nbsp;&nbsp;[**4.3 Metadata operations**](#Metadata-operations)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1 Create metadata record](#Metadata-create)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.2 Read a metadata record](#Metadata-read)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.3 Update a metadata record](#Metadata-update)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.4 Delete a metadata record](#Metadata-delete)<br/>
[**5. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>

### 1. Overview and vision
***

Until now, equivalent tools were existing for other programming languages (e.g. Java, Python) but not in R. [geonapi](https//github.com/eblondel/geonapi) intends to provide R native interface to the Geonetwork API, in order to facilitate publication of geographic metadata resources from R to [GeoNetwork](https://geonetwork-opensource.org/).

<a name="package_status"/>

### 2. Development status
***

The ``geonapi`` package currently supports the GeoNetwork legacy API, covering key versions of Geonetwork, including ``2.6.x``, ``2.10.x``, ``3.0.x``, ``3.2.x``, ``3.4.x``, ``3.6.x`` and ``3.8.x`` series.

The new Geonetwork REST API (Beta) is not supported yet.

``geonapi`` is published on CRAN [![CRAN_Status_Badge](http://www.r-pkg.org/badges/version/geonapi)](https://cran.r-project.org/package=geonapi). For the latest version of ``geonapi``, use the Github version.

<a name="package_credits"/>

### 3. Credits
***

(c) 2017, Emmanuel Blondel

Package distributed under MIT license.

If you use ``geonapi``, i would be very grateful if you can add a citation in your published work. By citing ``geonapi``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. You can get the preferred citationplease use the citation provided at this link [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1345012.svg)](https://doi.org/10.5281/zenodo.1345012) 

<a name="user_guide"/>

### 4. User guide
***

<a name="install_guide"/>

#### 4.1 How to install geonapi in R

The package can be installed from CRAN:
```R
install.packages("geonapi")
```

or from Github
```R
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github to install ``geonapi``. By default, package will be installed from ``master`` which is the current version in development (likely to be unstable). 

```R
require("devtools")
install_github("eblondel/geonapi")
```

<a name="GNManager"/>

#### 4.2 Connect to GeoNetwork API 

The main entry point of ``geonapi`` is the ``GNManager``. To configure it, enter the following line, specifying the base ``URL`` of your GeoServer, your credentials, and the version of the GeoNetwork you use (as string):
```R
GN <- GNManager$new(
    url = "http://localhost:8080/geonetwork", #base URL of the Geonetwork
    version = "3.6.0",
    user = "admin", pwd = "geonetwork", #credentials (ignore if you want to connect as anonymous user for metadata reading)
    logger = NULL
)
```

By default, the ``geonapi`` **logger** is deactivated. To enable the logger, specify the level of log you wish as parameter of the above R code. Two logging levels are available:

* ``INFO``: will print the ``geonapi`` logs. Three types of messages can be distinguished: ``INFO``, ``WARN``, ``ERROR``. The latter is generally associated with a ``stop`` and indicate an blocking error for the R method executed.
* ``DEBUG`` will print the above ``geonapi`` logs, and report all logs from HTTP requests performed with ``cURL``

<a name="Metadata-operations"/>

#### 4.3 Metadata record operations

<a name="Metadata-create"/>

##### 4.3.1 Create a metadata record

```R
  mdfile <- system.file("extdata/examples", "metadata.xml", package = "geonapi")
  created = GN$insertMetadata(file = mdfile, group = "1", category = "datasets")
  config <- GNPrivConfiguration$new()
  config$setPrivileges("all", c("view","dynamic","featured"))
  GN$setPrivConfiguration(id = created, config = config)
```

<a name="Metadata-read"/>

##### 4.3.2 Read a metadata record

```R
  id <- "my-metadata-identifier"
  md <- GN$getMetadataByUUID(id)
```

<a name="Metadata-update"/>

##### 4.3.3 Update a metadata record

```R
  id <- "my-metadata-identifier"
  md <- GN$getMetadataByUUID(id)
  md$setDataSetURI("new-dataset-uri")
  metaId <- GN$get(md$fileIdentifier, by = "uuid", output = "id")
  updated <- GN$updateMetadata(id = metaId, xml = md$encode()) 
```

<a name="Metadata-delete"/>

##### 4.3.4 Delete a metadata record

```R
  id <- "my-metadata-identifier"
  md <- GN$getMetadataByUUID(id)
  metaId <- GN$get(md$fileIdentifier, by = "uuid", output = "id")
  deleted <- GN$deleteMetadata(id = metaId)
```

<a name="package_issues"/>

### 5. Issue reporting
***

Issues can be reported at https://github.com/eblondel/geonapi/issues

