# File naming convention
If parameter file name is myparam.prm, the output files have a prefix of "myparam".

## Input files

| Extension	| Content | Format |
|---------------|---------------|---------------|
| .prm	| JRCLUST Parameters. See [[Parameter struct (P)]] | Plain text |
| .prb	| [[Probe file]] | Plain text |
| .bin or .dat | Raw recording file | Binary file (SpikeGL) |
| .meta	| Meta file for the raw recording (SpikeGL) | Binary file |
| _gt.mat | Ground truth file | Matlab data file |
| _trial.mat |	Trial time | Matlab data file |


## Output files

| Extension	| Content | Format |
|---------------|---------------|---------------|
| _jrc.mat | [[Master struct S0]]: spike info and cluster struct (S_clu)  | Matlab data file |
| _spkwav.jrc |	Filtered spike waveforms from a subset of channels | Binary file (16-bit integer) |
| _spkraw.jrc |	Raw spike waveforms from a subset of channels | Binary file (16-bit integer) |
| _spkfet.jrc | Feature values for each spike | Binary file (16-bit integer) |
| _log.mat | Log file for manual operations | Matlab data file |
| .log | Program log file | Plain text |
| .csv | Spike time, cluster number, max site | Comma separated file |
| _full.prm | Full .prm file that saves all the settings used by JRCLUST | Plain text |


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
| P | [[Parameter struct (P)]] | struct |