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

diagnostic and "winner" _k_-distribution files are in `/global/u1/e/emlawer/emlawer-g-point-reduction/HR_net_4CO2_trial0/diagnostics` at NERSC