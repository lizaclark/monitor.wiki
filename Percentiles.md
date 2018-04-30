Percentiles are calculated relative to the historical series (1981-2010) of simulated daily soil moisture, snow water equivalent, and total moisture data, as well as accumulated daily runoff using the `scipy.stats.percentileofscore()` function. In order to map these percentiles to a non-linear colorbar that corresponds better to the U.S. Drought Monitor colors and provides greater detail for extreme values, we transform the percentiles to a `category` from 1 to 10.

In this study, the Variable Infiltration Capacity ([VIC](vic.readthedocs.io)) model is run on a 1/16th-degree latitude-by-longitude resolution grid with 3 soil layers, 3 root zones, 5 snow bands, and 12 vegetation classes.

## Soil Moisture

Soil moisture is simulated for each soil layer. The reported soil moisture percentiles are calculated based on the sum of soil moisture for all 3 layers.

## Snow Water Equivalent

Snow water equivalent is zero in many areas either year-round or seasonally. SWE percentiles are not meaningful under a no snow condition, so we mask out any areas for which the long term (1981-2010) average SWE on the given day of year is less than 10 mm or the current SWE on the same day of the year is less than 10 mm.  In areas with glaciers, because VIC has neither a glacier model nor a method for separating seasonal from perennial snow, snow can accumulate continuously in a small number of grid cells. To account for this, we subtract Oct. 1 SWE from all dates in the same water year for each water year.

## Total Moisture

Total moisture is the sum of total column soil moisture and snow water equivalent. In this sum, SWE is included regardless of the magnitude.

## Accumulated Runoff

Runoff is summed to 7, 15, 30, 60, and 90 days prior to the current day of year. It is also summed from Oct. 1 to the current day of the same water year and Jan. 1 to the current day of the same calendar year. Percentiles are calculated for each accumulated sum. These periods were selected for consistency with precipitation and temperature in the [Climate Toolbox](https://climatetoolbox.org/tool/Climate-Mapper).
