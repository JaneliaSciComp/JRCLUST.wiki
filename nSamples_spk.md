nSamples_spk is the number of samples captured for spike waveforms.

nSamples_spk = diff(spkLim)+1  
spkLim = round([[P]].spkLim_ms * [[P]].[[sRateHz]] / 1000)