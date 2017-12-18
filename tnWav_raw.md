## Global variable

Raw spike waveforms

* Dimension: nSamples_raw x nSites_spk x nSpikes
* Format: [[int16]]
* The dimension is stored in S0.dimm_raw
* nSamples_raw = round([[P]].spkLim_raw_ms * [[P]].sRateHz / 1000); sRateHz: sampling rate (Hz)
* If spkLim_raw_ms==[], spkLim_raw_ms = spkLim_ms
* nSites_spk = 1 + [[P]].maxSite * 2

# See also
[[_spkraw.jrc]], [[mn2tn_wav_spk2_()]]