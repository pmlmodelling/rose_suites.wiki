The operational model

--schematic picture



The operational suite requires Rose and its dependencies to be installed on the host machine and any remotes servers used.

Instructions for phorcys and Ceto are [rose_install_instructions](rose_install).

Notes on running the suites are [[rose_suite_run_instructions | here]]

More detailed descriptions of the individual suites:

[download](download_operational_suite)
Run 6 hourly to download the latest forcing data from GFS (for forcing WRF) and from CMEMS (for forcing FVCOM open boundaries)

[WRF](WRF_operational_suite)
To run the WRF atmospheric model

[FVCOM](FVCOM_operational_suite)
To run FVCOM. A different suite instance is used for each domain.

[PYLAG](PYLAG_operational_suite)
Runs pylag on the latest forecast data if a file of particle start locations are uploaded.

[Regrid](Regrid_suite)
Regrids output from the FVCOM grid to CMEMS style regular grid

[Housekeeping](Housekeeping_suite)
Runs jobs to delete and archive output with the hope of stopping the operational output becoming overwhelming


I'm compiling a [list of possible dependencies/frailties](operational_model_dependencies)  that we may want to add fallbacks for

And there is a brief guide to [restarting the system](system_restart) when it inevitably falls over

