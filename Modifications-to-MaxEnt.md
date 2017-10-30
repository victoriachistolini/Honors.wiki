## Population Density Weights 
The reasoning behind using the population density weights was to help control for selection bias in the sampling effort. Since the reports of ticks are more likely in highly inhabited areas, then there is over sampling in these areas. This creates a bias in the model, however, since we are modeling tick-human interaction, than a fundamental piece of our model is understanding where there is high likelihood for people to encounter ticks. In order for people to encounter ticks, we need to understand how people are distributed. Thus we will add a population density parameter to the model. Another approach is to weight presence points as more or less important based on the population density of the area in which the tick was found. So here are two different experiments, one looking at weighting the presence points by population density. The other is looking at simply adding a new parameter to the model that is population density.  

## Creating a new population Density layer
<img src="https://github.com/victoriachistolini/Honors/blob/master/figures/CAN%2BUS-nwa-popdens%20(1).png">

Raster was created using the 2010 census data. The source that we downloaded the data is from:*****. There is a lot of missing data, so we need to interpolate the empty values.

