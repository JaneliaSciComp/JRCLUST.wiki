Returns spike waveforms from raw and filtered traces for given spike times ([[viTime_spk]]) and sites ([[viSite_spk]]).  Spike duration is specified in [[P]].[[spkLim_ms]] centered at the negative (or positive) peak. Neighboring sites are included within a fixed radius ([[P]].[[maxSite_merge_spk_um]], `r2` in the figure).

![](https://github.com/JaneliaSciComp/JRCLUST/blob/master/img/event_merge.png)

# Syntax
* [tnWav_raw, tnWav_spk, viTime_spk] = mn2tn_wav_(mnWav_raw, mnWav_spk, viSite_spk, viTime_spk, P)

# Input
* mnWav_raw: Raw traces (nSamples_load x nSites: int16)
* mnWav_spk: Filtered traces (nSamples_load x nSites: int16)
* [[viSite_spk]]: Spike sites
* [[viTime_spk]]: Spike times
* P: [[Parameters struct (P)]]

# Ouptut
* [[tnWav_raw]]: Raw spike waveforms ([[nSamples_spk]] x [[nSites_spk]] x nSpikes: int16)
* [[tnWav_spk]]: Filtered spike waveforms (nSamples_spk x nSites_spk x nSpikes: int16)
* [[viTime_spk]]: Shifted spike times only if [[P]].[[fRealign_spk]]==1. Disabled by default.
