# Delamere Definitions <a name="JD"></a>

From Jen Delamere, see `/nas/project/rc/rc2/jdelamer/archive_rrtmgp_lbl_runs/runs_rrtmgp_trialsforgptred_march2021/archive_rrtmgp_lw.txt` and `/nas/project/rc/rc2/jdelamer/archive_rrtmgp_lbl_runs/runs_lblrtm_v12_8/archive_notes_lbl.txt`:

> General Definitions
>
> lw: longwave
>
> sw: shortwave
>
> key (aka major): only has key species in each band (choices are: h2o, co2, o3, n2o, co, ch4, o2)
>
> minor: can be any key OR one of the xsections
>
> gas 01: H2O
>
> gas 02: CO2
>
> gas 03: O3
>
> gas 04: N2O
>
> gas 05: CO
>
> gas 06: CH4
>
> gas 07: O2
>
> minor-08: H2O continuum
>
> minor-09: CCL4
>
> minor-10: CFC11
>
> minor-11: CFC12
>
> minor-12: CFC22
>
> minor-13: HFC-143a
>
> minor-14: HFC-125
>
> minor-15: HFC-23
>
> minor-16: HFC-32
>
> minor-17: HFC-134a
>
> minor-18: CF4
>
> minor-19: NO2 (as a x-section)
>
> garand: 42 atmospheres, 7 species are populated (h2o,co2,o3,n2o,co,ch4,o3) + broadener
>
> garand-xsecs: garand + all cross sections (minor-09 to minor-19)
>
> garand-minor-09 (..19): garand + single cross-section

# _g_-Point Reduction Convention <a name="reduction"></a>

To start this _g_-point reduction work, Robert initially provided a template netCDF that has a `record` dimension that is largely consistent with Jen's (unit-offset) numbering scheme:

1. lblrtm-lw-flux-inputs-outputs-garand-all.nc
2. lblrtm-lw-flux-inputs-outputs-preind-all.nc
3. lblrtm-lw-flux-inputs-outputs-preind-dbl_ch4-all.nc 
4. lblrtm-lw-flux-inputs-outputs-preind-dbl_co2-all.nc 
5. lblrtm-lw-flux-inputs-outputs-preind-present_n2o-all.nc 
6. lblrtm-lw-flux-inputs-outputs-preind-quad_ch4-all.nc 
7. lblrtm-lw-flux-inputs-outputs-preind-quad_co2-all.nc 

Currently, these two schemes are largely consistent with each other through the 7th "record," and then we can adopt Jen's convention after that record. The files that she has provided, though, do not have the water vapor continuum record, so we have swapped it for `lblrtm-lw-flux-inputs-outputs-garand-xsecs-all.nc` and then continue with the numbering scheme for gases 9-19. The full suite of scenarios and their order in the `record` dimension of the netCDF (now zero-offset) is thus:

1. rrtmgp-lw-flux-inputs-outputs-garand-all.nc
2. rrtmgp-lw-flux-inputs-outputs-preind-all.nc
3. rrtmgp-lw-flux-inputs-outputs-preind-dbl_ch4-all.nc
4. rrtmgp-lw-flux-inputs-outputs-preind-dbl_co2-all.nc
5. rrtmgp-lw-flux-inputs-outputs-preind-present_n2o-all.nc
6. rrtmgp-lw-flux-inputs-outputs-preind-quad_ch4-all.nc
7. rrtmgp-lw-flux-inputs-outputs-preind-quad_co2-all.nc
8. rrtmgp-lw-flux-inputs-outputs-garand-xsecs-all.nc
9. rrtmgp-lw-flux-inputs-outputs-garand-minor-09-all.nc
10. rrtmgp-lw-flux-inputs-outputs-garand-minor-10-all.nc
11. rrtmgp-lw-flux-inputs-outputs-garand-minor-11-all.nc
12. rrtmgp-lw-flux-inputs-outputs-garand-minor-12-all.nc
13. rrtmgp-lw-flux-inputs-outputs-garand-minor-13-all.nc
14. rrtmgp-lw-flux-inputs-outputs-garand-minor-14-all.nc
15. rrtmgp-lw-flux-inputs-outputs-garand-minor-15-all.nc
16. rrtmgp-lw-flux-inputs-outputs-garand-minor-16-all.nc
17. rrtmgp-lw-flux-inputs-outputs-garand-minor-17-all.nc
18. rrtmgp-lw-flux-inputs-outputs-garand-minor-18-all.nc
19. rrtmgp-lw-flux-inputs-outputs-garand-minor-19-all.nc
