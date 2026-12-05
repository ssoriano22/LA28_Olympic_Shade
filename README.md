# LA28: Can Olympic Athletes Beat the Heat?

## Description

This repository contains files related to the Final Project Task 2 assignment "Urban heat around LA28 Olympic facilities" for EDS220, part of the UCSB MEDS 2027 graduate program. In this analysis, Landsat Collection 2 Level-2 surface temperature (lwir11) data from an image of Los Angeles (LA), California (CA) captured on 08-21-2026 will be used to determine how far LA28 facility area mean surface temperatures are above or below the average LA urban area surface temperature (degrees C).

The below directory tree maps out the layout of this repository:

```
.
├── data                            # Added to .gitignore
│   ├── la28-facilities.csv         # LA28 Facilities CSV
│   └── tl_2026_us_uac20            # U.S. Census Bureau TIGER/Line Shapefile Urban Areas
├── olympic_heat_shade.ipynb        # Jupyter Notebook for project analysis
├── .gitignore
└── README.md
```

## Data

**Landsat Data:** This data was accessed using MPC STAC - see notebook for details. U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: [https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2].

**Reference LA City Data:** This data was downloaded from the following website on Dec. 2, 2026: U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: [https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html].

**LA28 Venue Data:** A csv file accessed through the EDS220 course Google Drive, created by cross referencing the following two websites accessed on Nov. 24, 2026: 

LA28, “Venues,” LA28. 2026. Available: [https://la28.org/en/games-plan/venues.html]

Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: [https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics].

## Authors

Sophia Soriano - [GitHub](https://github.com/ssoriano22), [LinkedIn](https://www.linkedin.com/in/smsoriano22/)

## References

Bren School of Environmental Science & Management. (2026). Master of Environmental Data Science (MEDS). University of California, Santa Barbara. Retrieved December 4, 2026, from https://bren.ucsb.edu/masters-programs/master-environmental-data-science

Galaz García, C. (2026, October 2). EDS 220 – Working with environmental datasets [Course website]. Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

LA28. (2026). Venues. Retrieved November 24, 2026, from https://la28.org/en/games-plan/venues.html

U.S. Census Bureau. (2026). TIGER/Line shapefiles: 2020 Census urban areas (2026) [Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html

U.S. Geological Survey. (2026). Landsat Collection 2 Level-2 [Data set]. Microsoft Planetary Computer. https://doi.org/10.5066/P9OGBGM6

Venues of the 2028 Summer Olympics and Paralympics. (2026, November 24). In Wikipedia. https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics