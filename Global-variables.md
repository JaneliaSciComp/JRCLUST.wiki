JRCLUST caches three large matrices in RAM as global variables. They are for read-only and only one copy exists.

* [[tnWav_spk]]: Filtered spike waveforms (nSamples_spk x nSites_spk x `nSpikes`: int16)
* [[tnWav_raw]]: Raw spike waveforms (nSamples_raw x nSites_spk x `nSpikes`: int16)
* [[trFet_spk]]: Features for clustering (nSamples_spk x nSites_spk x `nSpikes`: single)