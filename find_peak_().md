# Syntax
* viSpk1 = find_peak_(vrWav1, thresh1, nneigh_min)

# Input
* vrWav1: filtered trace
* thresh1: spike detection threshold (referenced from [[P]].[[vnThresh_site]]).
* nneigh_min: Minimum nearest neighbors. If 1, at least left or right sample must pass the threshold. If 2, both left and right samples must pass the threshold. 

Default: [[P]].[[nneigh_min_detect]]=0.

# Output
* viSpk1: Spike times (at the peak)

See also: [[detect_spikes_()]], [[spikeDetectSingle_fast_()]]