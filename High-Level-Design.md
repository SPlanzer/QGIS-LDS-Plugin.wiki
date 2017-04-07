## Overview ## 
This is a personal development project. LINZ has recently developed a Spatial Solution Lifecycle framework and this is an opportunity to undertake a small project following the framework to development best practise.

The product to be produced is a QGIS Plugin for read the LDS public web services, displaying them to the user in QGIS and allowing one click importing of LDS datasets in the QGIS application. 

## Terminology ##
* **Continuous Integration (CI)** is the practice of merging all developer working copies to a shared mainline several times a day. This is oftern in conjunction with test automation whereby the merging of code triggers automated testing and test reporting. 
*DevOps: combination of cultural philosophies, practices, and tools that increases an organisation’s ability to deliver applications and services delivery at high velocity and quality
*Land Information New Zealand (LINZ): (Māori: Toitū Te Whenua) is the public service department of New Zealand charged with geographical information and surveying functions as well as handling land titles, and managing Crown land and property
*LINZ Data Service (LDS): LINZ web data publishing service
* QGIS: A cross-platform free and open-source desktop geographic information system (GIS) application that provides data viewing, editing and analysis of spatial data.
* QGIS Plugin: Plugins are a means to extend the core functionality of the QGIS software. 

## Requirements ##
### Mandatory ###
* A view to display all public LDS layers to a user
* **Filter functionality** to support users in discovering particular datasets
* **API Key management:** The ability for a user to input their API key once and the QGIS plugin persist the key. Methods for updating the key are also required. 
* **Help documentation** to be provided and easily accessed (e.g html doc)
* All code is tested where applicable via automated tests
* CI

### Desirable ###
* On import the plugin could also provide styling for each layer. This is not considered minimum viable product
* CQL Filter expressions could be included 


## Constraints ##
0.1 FTE 

## Principles ## 
Target solution development is to follow agile and iterative processes preferring early delivery of Minimal Viable Product and selected modern DevOps practices, such as automated development and testing.

## Architectural View ##

### Current Operating Model ###
Currently LDS data is be imported into the QGIS environment via the below common methods

#### QGIS tools using OGC exchange standards ####
This includes QGIS WFS, WMS/WMTS tools. This is the most efficient method for importing current data from the LINZ data service into the QGIS environment.

It does however require the user to search the LDS web interface for the datasets they required and initiate a new server connection. This requires some technical expertise, such as which OGC service to use, which connection string should be used and therefore which QGIS import tool is to be used. manning the LDS help desk I have personally seen this stop people obtaining the data they require.

#### Downloading LDS data ####
Data can be downloaded directly from the LDS and stored locally on the users disk. This can be time consuming when dealing with large data sets. Whereby modern OGC services will request only the data required this method requires downloading far more data than often require. Issues also arise with data currency when adopting this methods. While OGC service will provide the most current data, locally stored data can not be considered current. 

#### QGIS CSW Plugin ####
The [QGIS Meta Search Catalogue Client plugin](https://docs.qgis.org/2.6/en/docs/user_manual/plugins/plugins_metasearch.html) allows a user to add a data providers CSW catalogue and search the providers datasets. This plugin should also allow a user to import OGC datasets however this does not currently appear to be working with LDS datasets.

### Future Operating Model ###
The proposed QGIS tool would make use of the OGC service in a manner that does not require knowledge of the service. It is very much focused on simplicity that does not require the user to understand the data exchange.

It will act as a one stop shop for LDS data for QGIS users and allow the user to bring the data into the QGIS environment with one click

## Risk ##

### Reputation Risks ###
The project is to be initially released internally to LINZ staff. With this project having benefits to the wider public, providing a quality product is produced it will be released to the public. 

If the product is to be released to the public it has potential to impact either way on LINZ's reputation

#### Risk Mitigation ####
The product will have to go under scrutiny by senior developers to ensure it is suitable for public release. The developer will take responsibility to ensure the correct approval is given before any public release. 

### Compatibility Risks ###
QGIS 3-lts is schedule to be released 29/06/2018. The plugin is proposed to be developed for the QGIS2 API. This plugin would therefore not work with anyone running QGIS3

#### Risk Mitigation ####
This risk is being tolerated with all current LINZ plugin dev. There will need to be a piece of work to migrate all QGIS plugins to the QGIS 3 PAI.  

There are potentially steps that can be taken to help make the upgrade to QGIS 3 simple as possible in the future. Advice will need to be sought for this 

### Project Completion Risks ###
With this project having 0.1 FTE allocated the progress will be slow. This means that the project will span many other core LINZ projects and have the potential to be de-prioritised 

#### Risk Mitigation ####
Support from management to devote 0.1 FTE has already the granted. Time has been blocked out in the calendar each week equalling 0.1 FTE

## Roles and Responsibilities ##
| Role                           |                                 |
| -------------------------------|---------------------------------|
| Development                    | Simon Planzer (Spatial Analyst) |


## Cost Estimate ##
6-8 Months @0.1 FTE 
