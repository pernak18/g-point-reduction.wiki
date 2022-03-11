# Naming Convention

Resulting from a [Slack conversation](https://rrtmgp2.slack.com/archives/CB2ASR5B2/p1618246527097800) started by Robert:

> Since we have now settled on @Menno Veerman’s suggestion (rrtmgp-lw-nwp-g140-210421 or maybe rrtmgp-nwp-lw-g140-210421 ) may I go ahead and add our prototypes, along with a big stinking caveat?

# Version Numbers

Prototype: from [Slack conversation](https://rrtmgp2.slack.com/archives/CB2ASR5B2/p1614820459060700)

> cost function including components for 1) heating rates at every layer but the top one (relative weight 3); 2) net flux at surf, trop, and TOA (wt. 3); and 3) 4xCO2 net flux forcing at surf, trop, and TOA (wt. 1).  you can see that the net flux components has started to fray, but the others are hanging in there.
>
> Iteration 128
> Cost: 96.316122, Delta-Cost:
>	heating_rate, flux_net, flux_net_forcing = 70.9974, 124.3740, 88.0988

# Results

The cost diagnostics at the final iteration of [v0.1 release](https://github.com/pernak18/g-point-reduction/tree/v0.1) of the _g_-point reduction code (where we cut the number of _g_-points in half for the LW and SW) are:

```
Iteration 128
band10_coefficients_LW_g01-02_iter128.nc, Trial: 84, Cost: 118.764473, Delta-Cost: 2.0699
	flux_net, band_flux_net, heating_rate, heating_rate_7, flux_net_forcing_5, flux_net_forcing_6, flux_net_forcing_7, flux_net_forcing_9, flux_net_forcing_10, flux_net_forcing_11, flux_net_forcing_12, flux_net_forcing_13, flux_net_forcing_14, flux_net_forcing_15, flux_net_forcing_16, flux_net_forcing_17, flux_net_forcing_18 = 113.5947, 90.6815, 174.2331, 107.1839, 104.5321, 98.1737, 134.5906, 100.0000, 67.8260, 98.0498, 64.1422, 105.8882, 99.7019, 113.1595, 112.0786, 102.7855, 99.9564
```

Could not find the analogous output for the SW, but the cost is 105.567.

```
[wait for it...]
```