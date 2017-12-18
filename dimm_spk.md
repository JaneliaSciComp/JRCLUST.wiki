## [[Master struct (S0)]]

Dimension of filtered spike waveform: `nSamples_spk` x `nSites_spk` x `nSpikes`  
* `nSamples_spk` = diff(`spkLim`) + 1
    * `spkLim` = round([[P]].[[spkLim_ms]] * [[P]].[[sRateHz]])
* `nSites_spk` = [[P]].[[maxSite]] * 2 + 1
    * If [[P]].[[maxSite]]==[], nSites_spk includes all the neighboring sites within a radius ([[P]].[[maxDist_site_spk_um]]) from the peak site.

# See also
[[_spkwav.jrc]], [[tnWav_spk]]