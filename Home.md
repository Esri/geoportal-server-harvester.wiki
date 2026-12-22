# Esri Geoportal Server Harvester | Wiki Documentation

Esri Geoportal Server v2 consists of two separate modules -- **Catalog** and **Harvester**. Separate modules are helpful when users need harvesting capabilities without a catalog.

This Wiki documents how to install, configure, and use **Esri Geoportal Server Harvester**, while its sibling **[Esri Geoportal Server Catalog](https://github.com/Esri/geoportal-server-catalog/wiki)** is managed in a separate repository. 

Geoportal Server Harvester helps you harvest metadata from many sources into a local folder, [Esri Geoportal Server Catalog](https://github.com/Esri/geoportal-server-catalog/wiki), ArcGIS Enterprise, or ArcGIS Online.

## Latest Release
  * Click [here](https://github.com/Esri/geoportal-server-harvester/releases) for release notes and downloads

## Features  
  * Explore the Geoportal Server Harvester features - [Features](https://github.com/Esri/geoportal-server-harvester/wiki/Features)

## Installation
  * Install Geoportal Server Harvester - 4.x [Installation guide 4.x](https://github.com/Esri/geoportal-server-harvester/wiki/Installation-guide-4.x)
  * Install Geoportal Server Harvester - 3.x [Installation guide 3.x](https://github.com/Esri/geoportal-server-harvester/wiki/Installation-guide)

## Using Geoportal Server Harvester
Learn how to:
  * Use Geoportal Server Harvester - [Quick start guide](https://github.com/Esri/geoportal-server-harvester/wiki/Quick-start-guide)
  * Define input and output brokers - [Brokers](https://github.com/Esri/geoportal-server-harvester/wiki/Brokers)
  * Define and manage harvesting tasks - [Tasks](https://github.com/Esri/geoportal-server-harvester/wiki/Tasks)
  * Migrate metadata from Esri Geoportal Server 1.2.x - [Migration tool](https://github.com/Esri/geoportal-server-harvester/wiki/Migration-tool)
  
### Command Line Interface
  * Run Geoportal Server Harvester from the command line - [Command Line Interface](https://github.com/Esri/geoportal-server-harvester/wiki/Command-line-interface)
  
### Development Topics
  * How to Setup Harvester in an IDE - [Setup Harvester in an IDE](https://github.com/Esri/geoportal-server-harvester/wiki/Setup-Harvester-in-an-IDE)
  * The harvester stores the broker and task information in a small h2 database. Normally, you do not need to worry about that database, but if you do (out of hobby or necessity), you can start a built-in web front-end to h2 as follows:

```
java -cp <PATH_TO>\harvester\WEB-INF\lib\h2-2.1.210.jar org.h2.tools.Server
```
the `PATH_TO` is the location where your harvester web application is deployed. the `h2-2.1.210.jar` is the name (and version) of the h2 library. Your harvester version may have a h2 jar different from this example.

## Releases and Downloads
[Click here](https://github.com/Esri/geoportal-server-harvester/releases) for prior releases.
  * 4.1.0 - Released 18 Dec 2026
  * 4.0.0 - Released 8 July 2026
  * 3.0.0 - Released Sep 25
