Provided by Jen in `/nas/project/rc/rc2/jdelamer/archive_rrtmgp_lbl_runs`, the following single-scenario netCDFs are consolidated into a single netCDF with a `record` dimension:

1. [`charts-sw-inputs-outputs-clear_alb0_sza30.nc`](https://github.com/RobertPincus/rte-rrtmgp-paper-figures/blob/master/data/charts-sw-inputs-outputs-clear_alb0_sza30.nc)
2. `lblrtm-sw-flux-inputs-outputs-preind-all.nc`
3. `lblrtm-sw-flux-inputs-outputs-preind-dbl_ch4-all.nc`
4. `lblrtm-sw-flux-inputs-outputs-preind-dbl_co2-all.nc`
5. `lblrtm-sw-flux-inputs-outputs-preind-present_n2o-all.nc`
6. `lblrtm-sw-flux-inputs-outputs-preind-quad_ch4-all.nc`
7. `lblrtm-sw-flux-inputs-outputs-preind-quad_co2-all.nc`
8. `lblrtm-sw-flux-inputs-outputs-garand-all.nc`
19. `lblrtm-sw-flux-inputs-outputs-garand-minor-19-all.nc`

Note that there are only 9 scenarios, but the numbering scheme extends to 19. This convention is to stay consistent with the [LW](https://github.com/pernak18/g-point-reduction/wiki/LW-Forcing-Number-Convention). Input into the _g_-point reduction code requires "19" to be used for the minor 19 gas, and the software adjusts the index internally for extraction from the proper arrays. Like the LW, forcing for scenarios 3-7 is calculated with respect to scenario 2 (preindustrial all).

Minor 19 forcing is with respect to scenario 8 (LBL direct beam), which is only in the SW. We only have CHARTS (scattering/diffuse + direct beam) results for Garand atmospheres in the present day specifications. We could have the CHARTS results (scenario 1) as the baseline, but we explicitly describe this forcing scenario as an LBL-only calculation.
