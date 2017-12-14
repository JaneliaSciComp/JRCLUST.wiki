Detect spikes from each site and group multiple detected spikes according to the spatiotemporal limits. Redundant spike detection will be removed if there exists larger spikes within temporal ([[P]].[[spkRefrac_ms]]) and spatial range ([[P]].[[maxDist_site_um]]).

# Syntax
* [viTime_spk, vrAmp_spk, viSite_spk] = detect_spikes_(mnWav3, vnThresh_site, vlKeep_ref, P)

# Input
* mnWav3: filtered traces (nSamples_load x nSites: int16)
* [[vnThresh_site]]: Detection threshold for each site (nSites x 1: int16).
* vlKeep_ref: logical vector to enable spike detection (nSamples_load x 1: logical)
* P: [[Parameters struct (P)]]

# Output
* viTime_spk: Spike times
* vrAmp_spk: Spike amplitudes
* viSite_spk: Spike sites

# Operations
* [[spikeDetectSingle_fast_()]]: Perform spike detection independently for each channel based on threshold crossing of turning points. The operation is performed on GPU if available.
* [[spikeMerge_()]]: Removes redundant spikes detected if there are larger spikes within a spatiotemporal window ([[P]].[[spkRefrac_ms]], [[P]].[[maxDist_site_um]]). Multiple CPU cores are used to process multiple channels in parallel. 