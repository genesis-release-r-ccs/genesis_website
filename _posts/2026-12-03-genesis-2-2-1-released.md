---
title: GENESIS 2.2.1 released
excerpt_separator: "<!--more-->"
categories:
 - News
sidebar:
  nav: sidebar-basic
---

This version has the following updates.

-   (SPDYN) Bugfix: ABMD bias force, bias update, and output were not handled correctly with the VRES integrator
-   (SPDYN) Bugfix: segmentation fault in domain update when the first update does not occur at update_period (e.g., VRES with -   nbupdate_period = elec_long_period)
-   Add conversion of ABMD bias potential and reaction coordinate files to remd_convert
-   Bugfix: remd_convert failed to detect the log file header of spdyn and concatenated log files
-   remd_convert now warns when logout_period (or eneout_period) and abmdout_period differ
-   calc_reweight.py aligns bias potential and log records by STEP for each file
-   Bugfix: output file names in block mode and documentation of calc_normalize_weights.py
-   Bugfix: NaN handling and access to unallocated arrays in mbar_analysis (crash with input_types other than CV and US)
-   targetfile is now required in mbar_analysis for input_type = EneAll, REST, and MBGO, since the default target energy was incorrect
-   Bugfix: lipidthick_analysis did not assign the last lipid molecule to either leaflet
-   Bugfix: eigmat_analysis excluded seven instead of six modes from the contribution
-   Bugfix: missing commas in FORMAT strings, which caused runtime errors with gfortran 15 (hbond_analysis, hb_analysis, qval_analysis, PSF -   output, ATDYN/SPDYN/CGDYN logs)
-   Fix configure.ac so that --disable-qsimulate is not ignored
-   (ATDYN/SPDYN) Bugfix: reciprocal-space PME was partly computed in single precision in double-precision builds
-   (ATDYN/SPDYN) Bugfix: negative dihedral periodicity in AMBER prmtop files (e.g., written by ParmEd) is now read as its absolute value
-   (SPDYN) Bugfix: barostat_period was adjusted only on the main rank when it was not a multiple of thermostat_period, causing a crash in -   NPT simulations with MPI
-   (SPDYN) Bugfix: RMSG and pressure output were wrong with VRES when eneout_period was not a multiple of thermostat_period
-   (ATDYN/SPDYN) Bugfix: uninitialized padding in the random number generator state made restart files non-reproducible

Get GENESIS 2.2.1 now from our [download
page](https://github.com/genesis-release-r-ccs/genesis/releases/tag/v2.2.1)!
