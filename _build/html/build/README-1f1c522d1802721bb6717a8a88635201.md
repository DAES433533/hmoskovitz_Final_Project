# A Case Study on the Impacts of the Fort McMurray Wildfire on Surface Albedo

<img src="thumbnails/MODISanom_2017-2014.png" alt="thumbnail" width="300"/>

[![nightly-build](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/cookbook-template/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/475509405.svg)](https://zenodo.org/badge/latestdoi/475509405)

_See the [Cookbook Contributor's Guide](https://projectpythia.org/cookbook-guide) for step-by-step instructions on how to create your new Cookbook and get it hosted on the [Pythia Cookbook Gallery](https://cookbooks.projectpythia.org)!_

## Authors

Henry Moskovitz (https://github.com/hjmosk123)

## Introduction and Motivation

Boreal wildfire activity and associated boreal biomass emissions have increased substantially in recent decades, departing from the realm of natural variability and raising concerns about their impacts on the Arctic and global climate [@Hoecker:2020] [@Flannigan:2025] [@Blanchard-Wrigglesworth:2025]. State-of-the-art Earth system models such as those in the Coupled Model Intercomparison Project phase 6 (CMIP6) do not yet sufficiently account for the rise in boreal biomass emissions. The net climate forcing of boreal wildfires is a balance between their warming and cooling effects. Boreal biomass emissions are part greenhouse gases, which lead to warming, and part aerosols, which can lead to warming or cooling. Boreal fire aerosol emissions are generally found to be net-cooling [@Blanchard-Wrigglesworth:2025]. Additional climate forcing comes from changes in surface albedo after the fire and carbon sequestration from forest regrowth. Post-fire albedo cooling has historically been the dominant climate forcing of boreal fires, causing them to be net-climate-cooling [@Gerrevink:2026]. As global warming drives a shift in the boreal wildfire climate regime during the 21st century, it is likely that a reshuffling of the boreal fire climate forcing effects will occur. There is therefore an urgent need to reevaluate the net-climate forcing of boreal wildfire during the 21st century. This will require evaluating their aerosol emissions, greenhouse gas emissions, and surface albedo effects. This research project is a case study evaluating the effect of a large boreal wildfire on surface albedo during the month of March. This case study highlights the changes in surface albedo that can be detected with satellite imagery and determines whether reanalysis data can be used to assess the impact of post-fire albedo on past climate conditions.

The wildfire in this study began in May 2016 in Fort McMurray, Alberta. This fire serves as a good case study for post fire albedo because it was one of the largest wildfires on record at the time, and it burned a large swath of boreal forest. The month of March was chosen as the time period to study the post-fire albedo because it is a month where Fort McMurray is normally snow covered, while also receiving ample sunshine. Post-fire albedo cooling occurs when fires clear dark forest canopies, exposing the forest floor, which, when covered with snow during winter and spring, elevates the local albedo [@Gerrevink:2026]. Given the dependence of post-fire albedo cooling on the winter snowpack, global warming may weaken this effect over time by reducing the winter snowpack and causing earlier spring melt. Changes in post-fire albedo cooling are beyond the scope of this study. This study focusses on understanding detecting elevated post-fire albedo, which can serve as a foundation for future research.

## Research Questions
1.	Can post-fire surface albedo be easily detected and measured using remotely sensed surface albedo data?
2.	Can ERA5 be used to evaluate the impacts of boreal wildfires on past climate conditions?

## Data and Methods
Satellite albedo imagery used in this project was derived from the Global Climate Observing System (GCOS). The resolution of this imagery ranges from 1 km to 4 km depending on the year of the data. Additional albedo data shown in the second notebook was derived from Moderate Resolution Imaging Spectroradiometer (MODIS), which has a resolution of 500 meters.

For the GCOS albedo, broadband hemispheric albedo was analyzed. This is less realistic than blue-sky albedo, but it was the best option available with GCOS. MODIS provided blue-sky albedo; however, I decided not to use MODIS for the bulk of this project’s data analysis because of limited data availability. 
Reanalysis forecast albedo data was provided by the European Centre for Medium-Range Weather Forecasts reanalysis land model, ERA5-Land. ERA5-Land has a horizonal resolution of 9 km.

The timeline for this data analysis was from 1999 through 2020, looking specifically at the month of March. March was chosen because it is a month with ample snow cover and sunshine in northern Alberta. Each dataset was averaged based on time, which created monthly mean data. With monthly means calculated, albedo was simply plotted by selecting the variable and year of interest. Albedo anomaly was also plotted by subtracting the average pre-fire albedo from the post-fire year of interest.

To better understand how albedo was changing due to the fire, it was necessary to plot the location of the fire and use the fire’s boundary as a mask for additional data analysis. I was able to acquire a shape file containing historical wildfire perimeters from https://www.alberta.ca/wildfire-maps-and-data. Using the geometry corresponding to the Fort McMurray fire, I was able to define the fire’s boundary using the ‘concave hull’ function. The fire perimeter was then added to the albedo plots. A geometry mask was then used to define the pixels inside and outside of the fire perimeter. Those pixels could then be ignored to independently analyze changes in albedo inside or outside the fire perimeter. Splitting the data like this allowed me to create two data frames showing the interannual variability of albedo inside and outside of the perimeter. These data frames were then used to produce time series scatter plots and linear regression.

These methods, excluding the data masking and linear regression, were repeated to assess ERA5 forecast albedo.


## Results

Images showing GCOS broadband hemispheric albedo show review limited variability in albedo when compared year to year, as shown in {numref}`fig1` for years 2014-2020. Comparing the larger images in {numref}`fig2` and {numref}`fig3`, still reveals little change. However, after calculating mean albedo, albedo anomaly images can be produced, which are more revealing. {numref}`fig4` shows albedo anomaly for the years after the wildfire, 2017-2020. In {numref}`fig5`, the perimeter of the Fort McMurray fire is added to each plot, and it appears to closely match the boundary of positive an negative anomalies. Based on  {numref}`fig5`, it appears that wildfire did in fact lead to an elevation of surface albedo during the month of March.

To better understand the variability of March albedo, a mean albedo was calculated for each year (1999-2020) inside and outside the fire perimeter. A simple linear regression shows the change and distribution of albedo over time. In {numref}`fig6`, a sharp increase in albedo inside the fire perimeter can be observed after 2016. This is consistent with the expected rise in albedo post-fire. Outside the perimeter of the fire, the albedo is more variable, with a large spread around the mean. The $R^2$ of the albedo outside the fire perimeter was 0.0077 compared to 0.1743 inside the perimeter. However, despite the low $R^2$ value, the albedo outside the fire perimeter appears well distributed around the mean and shows now significant spike in the years after the fire.

Next ERA5 forecast albedo was plotted. In {numref}`fig7` and {numref}`fig8`, the coarse, 9 km resolution of the ERA5 data is apparent. The coarse resolution seems to cause ERA5 to be unable to capture the effect of the wildfire on the surface albedo. {numref}`fig9` and {numref}`fig10` show ERA5 forecast albedo anomaly for 2017 and 2018 with the fire perimeter and the fire perimeter does not appear to bound a defined change in albedo. It is worth noting that ERA5 does capture the broader rise in March albedo during 2018, shown in {numref}`fig5` and {numref}`fig10`.

## Conclusion

A key takeaway from this case study is that boreal wildfires can produce easily detectable increases in albedo during months with sunshine and snow cover. However, the post-fire elevated surface albedo can be lost in the noise of interannual changes in surface albedo elsewhere in boreal forest. This study observed many other locations with significant and spatially broad changes in surface albedo but was not able to attribute a cause to those changes in other locations. Further research studying the correlation of snowpack and interannual variability of surface albedo might provide some answers.

Given the important role of post-fire surface albedo in boreal fire climate forcings, it is revealing to see that ERA5 is unable to reproduce the post-fire elevated surface albedo. This may have implication for understanding how boreal wildfire activity will affect future climates. Boreal wildfire are a source of uncertainty in future climate projections for the Arctic. This case study may serve as an example as to why it is challenging to fully capture the boreal fire climate forcing potential. 


## Figures

```{figure} images/GCOSalbedo_2014-20.png
:width: 800px
:align: center
:name: fig1

GCOS Albedo during the month of March for the years 2014–2020.
```

```{figure} images/GCOSalbedo_2015.png
:width: 800px
:align: center
:name: fig2

GCOS albedo during the month of March 2015.
```

```{figure} images/GCOSalbedo_2017.png
:width: 800px
:align: center
:name: fig3

GCOS albedo during the month of March 2017.
```

```{figure} images/GCOSalbedo_anom_2017-2020.png
:width: 800px
:align: center
:name: fig4

GCOS albedo anomaly during the month of March 2017-2020.
```

```{figure} images/GCOSalbedo_anom_WithFirePerimeter_2017-2020.png
:width: 800px
:align: center
:name: fig5

GCOS albedo anomaly during the month of March 2017-2020 with the red line showing the perimeter of the Fort McMurray wildfire.
```

```{figure} images/GCOSalbedo_LinReg.png
:width: 800px
:align: center
:name: fig6

Time series plot with linear regression showing changes in albedo inside (red) and outside (blue) the perimeter of the fire.
```

```{figure} images/ERA5albedo_2015.png
:width: 800px
:align: center
:name: fig7

ERA5 forecast albedo during the month of March 2015.
```


```{figure} images/ERA5albedo_2017.png
:width: 800px
:align: center
:name: fig8

ERA5 forecast albedo during the month of March 2017.
```


```{figure} images/ERA5albedo_anom_17_plusPerim.png
:width: 800px
:align: center
:name: fig9

ERA5 forecast albedo anomaly during the month of March 2017 relative to March 2015.
```


```{figure} images/ERA5albedo_anom_18_plusPerim.png
:width: 800px
:align: center
:name: fig10

ERA5 forecast albedo anomaly during the month of March 2018 relative to March 2015.
```

## Data sources
- Fort McMurray wildire perimeter - (https://www.alberta.ca/wildfire-maps-and-data)
- Global Climate Observing System Albedo downloaded from the Climate Data Store (https://cds.climate.copernicus.eu/datasets/satellite-albedo?tab=overview)
- ERA5 Forecast Albedo downloaded from the Climate Data Store (https://cds.climate.copernicus.eu/datasets/derived-era5-land-daily-statistics?tab=overview)
- MODIS Blue Sky Albedo downloaded from Earth Data Search (https://search.earthdata.nasa.gov/search/granules?portal=above&p=C2113058037-ORNL_CLOUD&pg[0][v]=f&pg[0][gsk]=-start_date&q=albedo)

```{bibliography}



