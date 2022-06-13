The operational model

--schematic picture



The operational suite requires Rose and its dependencies to be installed on the host machine and any remotes servers used.

Instructions for phorcys and Ceto are [[Installing Rose]].

Notes on running the suites are [[rose_suite_run_instructions | here]]

More detailed descriptions of the individual suites:

[[Download suite]]
Run 6 hourly to download the latest forcing data from GFS (for forcing WRF) and from CMEMS (for forcing FVCOM open boundaries)

[[WRF suite]]
To run the WRF atmospheric model

[[FVCOM suite]]
To run FVCOM. A different suite instance is used for each domain (Tamar and Rosa)

[[PyLAG suite]]
Runs pylag on the latest forecast data if a file of particle start locations are uploaded.

[[Regrid suite]]
Regrids output from the FVCOM grid to CMEMS style regular grid

[[Housekeeping suite]]
Runs jobs to delete and archive output with the hope of stopping the operational output becoming overwhelming

[[Regrid suite]]
Regrids output from the FVCOM grid to CMEMS style regular grid

[[MyCOAST website]]
Produces the plots to update the operational model website (https://plymouthmarineforecasts.org/)

I'm compiling a [[Operational model dependencies]]  that we may want to add fallbacks for

And there is a brief guide to [[Restarting the system]] when it inevitably falls over

