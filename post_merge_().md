Merge units based on the mean spike waveforms. Unit pairs with correlation above the threshold (P.maxWavCor) is automatically merged.

# Syntax
* [S_clu, S0] = post_merge_(S_clu, P, fPostCluster)

# Input
* [[S_clu]]
* [[P]]
* fPostCluster: flag to call [[postCluster_()]] function. Defauult: 1. This function assigns the cluster membership

# Output
* [[S_clu]]: Cluster index [[S_clu]].[[viClu]] gets updated, as well as cluster quality metrics, mean unit waveforms and waveform correlation matrix ([[S_clu]].[[mrWavCor]]).
* [[S9]]