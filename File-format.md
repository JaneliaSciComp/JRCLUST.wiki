# File naming convention
If parameter file name is myparam.prm, the output files have a prefix of "myparam".

## Input files

| Extension	| Content | Format |
|---------------|---------------|---------------|
| .prm	| [[Parameter file]] | Plain text |
| .prb	| [[Probe file]] | Plain text |
| .bin or .dat | Raw recording file | Binary file (SpikeGL) |
| .meta	| Meta file for the raw recording (SpikeGL) | Binary file |
| _gt.mat | Ground truth file | Matlab data file |
| _trial.mat |	Trial time | Matlab data file |

## Output files

| Extension	| Content | Format |
|---------------|---------------|---------------|
| _spkwav.jrc |	Filtered spike waveforms from a subset of channels | Binary file (16-bit integer) |
| _spkraw.jrc |	Raw spike waveforms from a subset of channels | Binary file (16-bit integer) |
| _fet.jrc | Feature values for each spike | Binary file (16-bit integer) |
| _jrc.mat | Spike timing, location and cluster numbers. Cluster-specific information is stored in “S_clu” struct.  | Matlab data file |
| _log.mat | Log file for manual operations | Matlab data file |
| .log | Program log file | Plain text |
| .csv | Spike time, cluster number, max site | Comma separated file |
| _full.prm | Full .prm file that saves all the settings used by JRCLUST | Plain text |
