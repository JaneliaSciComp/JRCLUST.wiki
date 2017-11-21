Apply filter and common average referencing

# Syntax
* [mnWav2, vnWav2_mean] = filt_car_(mnWav2, [[P]])
* [mnWav2, vnWav2_mean] = filt_car_(mnWav2, [[P]], mnWav1_pre, mnWav1_post, fTrim_pad)

# Input
* mnWav2: raw traces (nSamples_load x nSites: int16)
* [[P]]: Parameters struct
* mnWav1_pre: previous traces to pad to remove filter artifact
* mnWav1_post: next traces to pad to remove filter artifact
* fTrim_pad: flag to trim the padding or not.

# Output
* mnWav2: filtered and CAR subtracted waveform
* vnWav2_mean: mean across all sites excluding bad sites: [[P]].[[viSiteZero]].

# Operations
* Filter according to the filter setting ([[P]].[[vcFilter]])  
* [[wav_car_()]]: subtract CAR ([[common average reference]]) (if [[P]].vcCommonRef == 'mean').