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

# Cluster struct (S_clu)
| Extension	| Content | Format |
|---------------|---------------|---------------|
| nClu | Number of clusters | double |
| viClu	| Cluster index for each spike (0 is a noise cluster, negative numbers are deleted clusters) | nSpikes x 1: int32  |
| viClu_auto | Automated output for cluster index | nSpikes x 1: int32 |
| viSite_clu | Center site for each cluster | 1 x nClu: double |
| vrPosX_clu | Center x position for each cluster | Vector of double |
| vrPosY_clu | Center y position for each cluster | Vector of double |
| csNote_clu | Manual annotation for each cluster | Cell string |
| trWav_spk_clu | Mean filtered waveforms for each cluster (centered, nSites_spk=2 x maxSites + 1) | nSamples x nSites_spk x nClusters: single |
| tmrWav_spk_clu | Mean filtered waveforms for each cluster (all sites)	| nSamples x nSites x nClu: single |
| trWav_raw_clu	| Mean raw waveforms for each cluster (centered) | 2xnSamples x nSites_spk x nClu: single |
| tmrWav_raw_clu | Mean raw waveforms for each cluster (all sites) | 2xnSamples x nSites x nClu: single |
| mrWavCor | Waveform correlation between clusters | nClu x nClu: double |
| vnSite_clu | Cluster quality: number of sites exceeding the detection threshold | nClu x 1: double |
| vrVmin_clu | Cluster quality: negative peak voltage per cluster | 1 x nClu: single |
| vrSnr_clu | Signal to noise ration for each cluster (SNR  = Vpeak / Vrms) | nClu x 1: single |
| rho | DPCLUS density parameter | 1 x nSpikes: single |
| delta | DPCLUS distance to the nearest neighbor having a greater rho | 1 x nSpikes: single |
| ordrho | DPCLUS index ordered by the density (rho) | 1 x nSpikes: double |
| dc | DPCLUS distance cut-off | 1 x nSpikes: single |
| nneigh | DPCLUS nearest neighbor	| 1 x nSpikes: uint32  |
| icl | DPCLUS 	nClu x 1: double |

### Parameter struct P in _jrc.mat
See [[Parameter file]]