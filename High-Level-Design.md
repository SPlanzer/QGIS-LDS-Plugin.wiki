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
On import the plugin could also provide styling for each layer. This is not considered minimum viable product


## Constraints ##


## Assumptions ##

## Principles ## 
Target solution development is to follow agile and iterative processes preferring early delivery of Minimal Viable Product and selected modern DevOps practices, such as automated development and testing.

## Architectural View ##

### Current Operating Model ###
Commonly LDS data can be imported into the QGIS environment via the below methods

#### QGIS tools using OGC exchange standards ####
This includes QGIS WFS, WMTS tools. This is the most efficient method for importing current data from the LINZ data service.

It does however require the user to search the LDS web interface for the datasets they required and initiate a new server connection. This requires some technical expertise, such as which OGC service is best and therefore which QGIS import tool is to be used. manning the LDS help desk I have personally seen this stop people obtaining the data they require

#### Downloading LDS data ####
Data can be downloaded directly from the LDS and stored locally on the users disk. This can be time consuming when dealing with large data sets. Whereby modern OGC services will request small bits of data this method requires downloading far more data than often require. Issues also arise which data currency when adopting this mean. While OGC service will provide LINZ most current data, locally stored data can not be considered current. 

#### QGIS CSW Plugin ####
The [QGIS Meta Search Catalogue Client plugin](https://docs.qgis.org/2.6/en/docs/user_manual/plugins/plugins_metasearch.html) allows a user to add a data providers CSW catalogue and search the providers datasets. This plugin should also allow a user to import OGC datasets however this does not currently appear to be working with LDS datasets.

### Future Operating Model ###
The proposed QGIS tool would make use of the OGC service but 


#### Backup and Disaster Recovery ####

#### Supporting Future Development ####


## Risk ##

### Data Loss Risk ###

#### Risk Mitigation ####

### Extended Downtime Risk ###

#### Risk Mitigation ####


### Target Application Parameterisation Risks ###

#### Risk Mitigation ####

### Interference Configuration Risk ###

#### Risk Mitigation ####

### Orchestration Risk ###

#### Risk Mitigation ####


### Reputation Risks ###


#### Risk Mitigation ####


### Compatibility Risks ###


#### Risk Mitigation ####
 
 

## Security ##


## Roles and Responsibilities ##
| Role                           |                                 |
| -------------------------------|---------------------------------|
| Technical lead                 | Ivan Mincik (Spatial Architect) |   
| Project Manager                | TO DO **???**                   | 
| Automation                     | Simon Planzer (Spatial Analyst) |
| Documentation                  | Simon Planzer (Spatial Analyst) |         
| User Acceptance                | NZGB Resource                   |
| Supplier of hardware resource  | Datacom                         |

## Cost Estimate ##
