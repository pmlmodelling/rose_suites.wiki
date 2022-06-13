Currently downloads the AMM15 and GFS data

The AMM15 is automatically subsetted to a domain covering just the rosa domain (in order to save memory in the interpolation steps). This is done in get_nws_forecast.sh in the get_CMEMS_data app. I should extract the subsetting to the conf file to make it less opaque
