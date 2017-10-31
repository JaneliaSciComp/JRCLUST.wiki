Detect spikes from each site

# Syntax
 [viSpk1, vrSpk1, thresh1] = spikeDetectSingle_fast_(vrWav1, P, thresh1)

# Input
* vrWav1: filtered trace (nSamples_load x 1: int16)
* P: [[Parameters struct (P)]]
* thresh1: Spike detection threshold (int16)

# Output
* viSpk1: Spike times
* vrSpk1: Spike amplitudes (always negative)
* thresh1: Spike detection threshold calculated from [[P]].[[qqThresh]] if thresh1==[] is supplied.

# Operation
* [[find_peak_()]]: Find turning points (peak) that exceeds the threshold. Negative peaks are detected if [[P]].[[fDetectBipolar]]==0, otherwise both peaks are detected.