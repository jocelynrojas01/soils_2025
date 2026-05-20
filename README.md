# soils_2025

Data analyses for 2025 soil health data

## Research Question

How do coupled soil-builing practices impacts soil health in urban community gardens in the Central Coast of California?

## Data Overview

Goal: Test how soil management factors (fallow, none, single, multi) influence soil health indicators

### Independent Variables

`sbp_count`: number of soil building practices used in each "treatment" plot

-   *Fallow*: **fallow area** of the garden (garden pathway, edges, etc)
-   *None*: active plot with **no obvious use** of soil building practices
-   *Single*: active plot using **one** soil building practice
-   *Multi*: active plot using **2 or more** soil building practices

#### Covariates

Plot area and the number of crops grown in a plot varied within and across garden sites.

-   `plot_area`: (units: **m\^2**)
-   `crop_count`: (number of crops within the sampled plot area)

#### Random Factor

This dataframe includes data from 8 garden sites.

-   `site`: Aptos, Watsonville, Grange, BeachFlats, Trescony, Berryessa, Prusch, and LaColina

### Dependent Variables

Soil health indicators:

-   `gwc`: gravimetric water content (soil moisture - units: **g water/g soil**)
-   `bulk_density` (units: **g/cm\^3**)
-   `ph`
-   `ec`: electrical conductivity (units: **µS/cm**)
-   `aps_count`: number of arthropods in each "treatment" plot
-   `as_index`: aggregate stability index (values from SLAKES app)
-   `nh4`: ammonia (units: **µg N/g dry soil**)
-   `no3`: nitrate (units: **µg N/g dry soil**)

## Statistical Models

-   Linear mixed models
