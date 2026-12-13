# Examining the connection between ARs and fog deposition at Swampy Summit, Dunedin, New Zealand
This repository will contain all data and code used to write a paper that currently does not exist **(but watch this space!)**. 

**Data** contains two folders: 
- **'raw'**, which includes 15-minute interval AWS data from the University of Otago's Swampy Summit station. 
- **'external'**, which contains 1) ARDT output from the tARget v4 algorithm by Guan and Waliser (2024)(https://www.nature.com/articles/s41597-024-03258-4), which can be retrieved from https://dataverse.ucla.edu/dataset.xhtml?persistentId=doi:10.25346/S6/ZSW7UN, and 2) hourly interval rainfall data from the Otago Regional Council's rain gauge at Swampy Summit, which can be retrieved from https://envdata.orc.govt.nz/AQWebPortal/Data.
- a third folder that creates itself magically called **'interim'** to host all of the permutations of the original data.

The **scripts** folder contains multiple Python scripts that can be run individually in VS code, or via **the .sh script that jamie is yet to create!**. This folder contains:
- **03_filter_and_index.py**, which opens the full record and filters out the fog record based on the following:
- - drop fog readings when rainfall occurs simultaneously (fog harp collecting rain)
- - drop fog readings for two hours once rainfall stops (evaporation of rain from harp)
- - drop fog readings when AirTC is less than 0.5C (moisture freezing on harp)
- - drop fog readings for two hours following warming past 0.5C (evaporation of ice from harp)
- - drop fog readings that occur an hour before rainfall starts (coarseness of rainfall record)
- - if fog occurs for more than an hour before rainfall begins, tag it as a fog+rain event (even if other readings are dropped from the record)
- - drop fog readings where RH is less than 80% (false reading)
 
**coming soon to a github repo near you!**
