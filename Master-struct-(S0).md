# Master struct (S0)
| Name | Content | Data format |
|--------------------|--------------------|--------------------|
| viTime_spk | Spike timing in ADC sample unit | nSpikes x 1: int32 |
| viSite_spk | File path to a probe settings | nSpikes x 1: int32 |
| vrAmp_spk | Spike amplitude (local min. after filtering) | nSpikes x 1: int16 |
| cviSpk_site | Cell of spike index (for _spk prefix) per site | Cell of vector of int32 |
| vrThresh_site | Detection threshold per site | 1 x nSites: single |
| dimm_spk | Dimensions for spike waveforms (stored in _spkwav.bin file) | 1 x 3: double |
| dimm_raw | Dimensions for the raw spike waveforms (stored in _spkraw.bin file) | 1 x 3: double |
| dimm_fet | Dimensions for the features (stored in “_fet.bin” file)	| 1 x 3: double |
| dimm_fet_sites | Dimensions for the feature sites (stored in “_fet_sites.bin” file) | nSites x 1: double |
| runtime_detect | CPU time to run spike detection in sec | double |
| runtime_sort | CPU time to run spike sorting in sec | double |
| S_clu | [[Cluster struct (S_clu)]] | struct |
