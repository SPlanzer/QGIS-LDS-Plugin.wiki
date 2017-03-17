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
* A view to display all public LDS layers to a user
* **Filter functionality** to support users in discovering particular datasets
* **API Key management:** The ability for a user to input their API key once and the QGIS plugin persist the key. Methods for updating the key are also required. 
* **Help documentation** to be provided and easily accessed (e.g html doc)
* All code is tested where applicable via automated tests
* CI