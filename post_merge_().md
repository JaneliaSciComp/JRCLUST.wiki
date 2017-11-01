Merge units based on the mean spike waveforms. Unit pairs with correlation above the threshold (P.maxWavCor) is automatically merged.

# Syntax
* [S_clu, S0] = post_merge_(S_clu, P, fPostCluster)

# Input
* [[S_clu]]
* [[P]]
* fPostCluster: flag to call [[postCluster_()]] function. Defauult: 1. This function assigns the cluster membership

# Output
* [[S_clu]]: Cluster index [[S_clu]].[[viClu]] gets updated, as well as cluster quality metrics, mean unit waveforms and waveform correlation matrix ([[S_clu]].[[mrWavCor]]).
* [[S0]]

# Operations
* [[postCluster_()]]: Assign spike memberships based on Rho and Delta values ([[DPCLUS]])
* [[post_merge_wav_()]]: Apply automated merging based on the waveform similarity
* [[S_clu_position_()]]: Sort the units based on their their peak sites and then by amplitudes.
* [[S_clu_quality_()]]: Compute the cluster quality scores

