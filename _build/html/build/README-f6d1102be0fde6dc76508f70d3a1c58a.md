# A Case Study on the Impacts of the Fort McMurray Wildfire on Surface Albedo

<img src="thumbnails/MODISanom_2017-2014.png" alt="thumbnail" width="300"/>

[![nightly-build](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/cookbook-template/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/475509405.svg)](https://zenodo.org/badge/latestdoi/475509405)

_See the [Cookbook Contributor's Guide](https://projectpythia.org/cookbook-guide) for step-by-step instructions on how to create your new Cookbook and get it hosted on the [Pythia Cookbook Gallery](https://cookbooks.projectpythia.org)!_

## Authors

Henry Moskovitz (https://github.com/hjmosk123)

## Introduction and Motivation

Boreal wildfire activity and associated boreal biomass emissions have increased substantially in recent decades, departing from the realm of natural variability and raising concerns about their impacts on the Arctic and global climate (Hoecker, Higuera, Kelly, & Hu, 2020) (Hanes, et al., 2025) (Blanchard-Wrigglesworth, DeRepentigny, & Frierson, 2025). State-of-the-art Earth system models such as those in the Coupled Model Intercomparison Project phase 6 (CMIP6) do not yet sufficiently account for the rise in boreal biomass emissions. The net climate forcing of boreal wildfires is a balance between their warming and cooling effects. Boreal biomass emissions are part greenhouse gases, which lead to warming, and part aerosols, which can lead to warming or cooling. Boreal fire aerosol emissions are generally found to be net-cooling (Blanchard-Wrigglesworth, DeRepentigny, & Frierson, 2025). Additional climate forcing comes from changes in surface albedo after the fire and carbon sequestration from forest regrowth. Post-fire albedo cooling has historically been the dominant climate forcing of boreal fires, causing them to be net-climate-cooling (Gerrevink, et al., 2026b). As global warming drives a shift in the boreal wildfire climate regime during the 21st century, it is likely that a reshuffling of the boreal fire climate forcing effects will occur. There is therefore an urgent need to reevaluate the net-climate forcing of boreal wildfire during the 21st century. This will require evaluating their aerosol emissions, greenhouse gas emissions, and surface albedo effects. This research project is a case study evaluating the effect of a large boreal wildfire on surface albedo during the month of March. This case study highlights the changes in surface albedo that can be detected with satellite imagery and determines whether reanalysis data can be used to assess the impact of post-fire albedo on past climate conditions.

The wildfire in this study began in May 2016 in Fort McMurray, Alberta. This fire serves as a good study for post fire albedo because it was one of the largest wildfires on record at the time, and it burned a large swath of boreal forest. The month of March was chosen as the time period to study the post-fire albedo because it is a month where Fort McMurray is normally snow covered, while also receiving ample sunshine. Post-fire albedo cooling occurs when fires clear dark forest canopies, exposing the forest floor, which, when covered with snow during winter and spring, elevates the local albedo (Gerrevink, et al., 2026b). Given the dependence of post-fire albedo cooling on the winter snowpack, global warming may weaken this effect over time by reducing the winter snowpack and causing earlier spring melt. Changes in post-fire albedo cooling are beyond the scope of this study. This study focusses on understanding detecting elevated post-fire albedo, which can serve as a foundation for future research.

## Research Questions
1.	Can post-fire surface albedo be easily detected and measured using remotely sensed surface albedo data?
2.	Can ERA5 be used to evaluate the impacts of boreal wildfires on past climate conditions?

## Data
Satellite albedo imagery used in this project was derived from the Global Climate Observing System (GCOS). The resolution of this imagery ranges from 1 km to 4 km depending on the year of the data. Additional albedo data shown in the second notebook was derived from Moderate Resolution Imaging Spectroradiometer (MODIS), which has a resolution of 500 meters.
Reanalysis forecast albedo data was provided by the European Centre for Medium-Range Weather Forecasts reanalysis land model, ERA5-Land. ERA5-Land has a horizonal resolution of 9 km. 
To define the perimeter of the Fort McMurray fire, historic fire data was acquired at alberta.ca. 


## Methods

This cookbook is cromprised of three sections: 
Notebook 1: Global Climate Observing System (GCOS) and ERA5 Albedo Analysis
Notebook 2: Moderate Resolution Imaging Spectroradiometer (MODIS) 

## Results

Images showing GCOS broadband hemispheric albedo show review limited variability in albedo when compared year to year, as shown in Figure 1 for years 2014-2020. Comparing the larger images in Figures 2 and 3, still reveals little change. However, after calculating mean albedo, albedo anomaly images can be produced, which are more revealing. Figure 4 shows albedo anomaly for the years after the wildfire, 2017-2020. In Figure 5, the perimeter of the Fort McMurray fire is added to each plot, and it appears to closely match the boundary of positive an negative anomalies. Based on Figure 5, it appears that wildfire did in fact lead to an elevation of surface albedo during the month of March.

To better understand the variability of March albedo, a mean albedo was calculated for each year (1999-2020) inside and outside the fire perimeter. A simple linear regression shows the change and distribution of albedo over time. In Figure 6, a sharp increase in albedo inside the fire perimeter can be observed after 2016. This is consistent with the expected rise in albedo post-fire. Outside the perimeter of the fire, the albedo is more variable, with a large spread around the mean. The R2 of the albedo outside the fire perimeter was 0.0077 compared to 0.1743 inside the perimeter. However, despite the low R2 value, the albedo outside the fire perimeter appears well distributed around the mean and shows now significant spike in the years after the fire.

Next ERA5 forecast albedo was plotted. In Figures 7 and 8, the course, 9 km resolution of the ERA5 data is apparent. The coarse resolution seems to cause ERA5 to be unable to capture the effect of the wildfire on the surface albedo. Figures 9 and 10 show ERA5 forecast albedo anomaly for 2017 and 2018 with the fire perimeter and the fire perimeter does not appear to bound a defined change in albedo. It is worth noting that ERA5 does capture the broader rise in March albedo during 2018, shown in Figures 5 and 10.

## Conclusion

Key takeaways from this case study are the boreal wildfires can produce easily detectable increases in albedo during months with sunshine and snow cover. However, the post-fire elevated surface albedo can be lost in the noise of interannual changes in surface albedo elsewhere in boreal forest. This study observed many other locations with significant and spatially broad changes in surface albedo but was not able to attribute a cause to those changes in other locations. Further research studying the correlation of snowpack and interannual variability of surface albedo might provide some answers.

Given the important role of post-fire surface albedo in boreal fire climate forcings, it is revealing to see that ERA5 is unable to reproduce the post-fire elevated surface albedo. This may have implication for understanding how boreal wildfire activity will affect future climates. Boreal wildfire are a source of uncertainty in future climate projections for the Arctic. This case study may serve as an example as to why it is challenging to fully capture the boreal fire climate forcing potential. 


## Figures
1
```{figure} images/GCOSalbedo_2014-20.png
:width: 800px
:align: center
:name: fig-albedo-2017-2020

GCOS Albedo during the month of March for the years 2014–2020.
```
2
```{figure} images/GCOSalbedo_2015.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

GCOS albedo during the month of March 2015.
```
3
```{figure} images/GCOSalbedo_2017.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

GCOS albedo during the month of March 2017.
```
4
```{figure} images/GCOSalbedo_anom_2017-2020.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

GCOS albedo anomaly during the month of March 2017-2020.
```
5
```{figure} images/GCOSalbedo_anom_WithFirePerimeter_2017-2020.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

GCOS albedo anomaly during the month of March 2017-2020 with the red line showing the perimeter of the Fort McMurray wildfire.
```
6
```{figure} images/GCOSalbedo_LinReg.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

Time series plot with linear regression showing changes in albedo inside (red) and outside (blue) the perimeter of the fire.
```
7
```{figure} images/ERA5albedo_2015.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

ERA5 forecast albedo during the month of March 2015.
```

8
```{figure} images/ERA5albedo_2017.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

ERA5 forecast albedo during the month of March 2017.
```

9
```{figure} images/ERA5albedo_anom_17_plusPerim.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

ERA5 forecast albedo anomaly during the month of March 2017 relative to March 2015.
```

10
```{figure} images/ERA5albedo_anom_18_plusPerim.png
:width: 800px
:align: center
:name: fig-albedo-fire-2017-2020

ERA5 forecast albedo anomaly during the month of March 2018 relative to March 2015.
```

## References
- Blanchard-Wrigglesworth, E., DeRepentigny, P., & Frierson, D. M. (2025). Increasing boreal fires reduce future global warming and sea ice loss. PNAS, 122(23), 1-10.
- Gerrevink, M. v., Veraverbeke, S., Cooperdock, S., Potter, S., Zhong, Q., Moubarak, M., . . . Rogers, B. (2026). Climate impacts from North American boreal forest fires. Nature Geoscience, 19(4), 455–461. doi:https://doi.org/10.1038/s41561-026-01940-3
- Hanes, C., Jainb, P., Wangb, W., X. W., Parisienb, M.-A., Littleb, J., & Flannigan, M. (2025). Fire regime changes in Canada: an update. Canadian Journal of Forest Research, 55, 1-11. Retrieved from https://doi.org/10.1139/cjfr-2025-0209
- Hoecker, T., Higuera, P., Kelly, R., & Hu, F. S. (2020). Arctic and boreal paleofire records reveal drivers of fire activity and departures from Holocene variability. Ecology, 101(9), 1-17. doi:https://doi.org/10.1002/ecy.3096






