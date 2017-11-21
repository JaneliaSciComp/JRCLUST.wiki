Apply automated merging based on the waveform similarity.

# Syntax
* [[S_clu]] = post_merge_wav_([[S_clu]], nRepeat_merge, [[P]])

# Input
* [[S_clu]]
* nRepeat_merge: 
* [[P]]

# Output
* [[S_clu]]

# Operations
* [[S_clu_wav_()]]: Compute cluster mean waveform
* [[S_clu_wavcor_()]]: Compute the waveform correlations
* [[S_clu_wavcor_merge_()]]: Repeat merging based on the waveform correlations up to [[P]].[[nRepeat_merge]] times