Clustering step is performed using sort_() function ("sort" command) that uses a density-based clustering (DPCLUS) method [Rodriguez and Laio, Science'14](http://science.sciencemag.org/content/344/6191/1492). DPCLUS computes two clustering parameters (density and distance) locally in time and space. Distributed spatiotemporal sorting combined with GPU usage significantly reduces the clustering time. DPCLUS algorithm assigns a nearest neighbor to each spike that points to a higher density gradient. Cluster memberships are first assigned to the density peaks having outlier density and distance values. The membership information is then recursively copied to their nearest neighbors by following the density gradient from the peak. Since the nearest neighbor can exist at a different site, the membership assignment is globally propagated to all sites. After the initial clustering using DPCLUS, clusters with similar mean raw waveforms are merged based on the similarity score using cross-correlation. To deal with probe drift, three copies of waveforms are computed per unit based on their center of mass locations. The similarity score takes the highest value of the waveform pairs (3x3 matrix for each pair of units being compared). The similarity score is computed by taking the highest correlation value by shifting time between two unit waveforms up to +/-0.25 ms (see [[P]].[[spkRefrac_ms]]).

# Syntax
* S0 = sort_(P)

# Input
* P: [[Parameters struct (P)]]

# Output
* S0: [[Master struct (S0)]]

# Precondition
* Spike detection is already done using [[detect_()]]. [[is_detected_()]] checks whether the spike detection is already done. "jrc sort" command calls [[detect_()]] if [[is_detected_()] returns false.

# Operations
* [[fet2clu_()]]: Cluster the spike features ([[trFet_spk]])
    * [[cluster_spacetime_()]]: Apply spatiotemporal [[DPCLUS]] (divide and conquer density-based clustering)
        * For each site, compute Rho (density) and Delta (distance) values for each spike using [[DPCLUS]] clustering
        * [[calc_dc2_()]]: Compute distance cut-off value (dc) based on the P.[[dc_percent]] parameter.
        * [[cuda_rho_()]]: Compute local density (rho) per each spike using GPU.
        * [[cuda_delta_()]]: Compute separation distance (delta) per each spike using GPU.
* [[postCluster_()]]: Group clusters using rho and delta values (see P.[[rho_cut]], P.[[delta1_cut]]), and apply automated merging based on the mean unit waveforms
* [[post_merge_()]]: Merge units based on the mean spike waveforms. Unit pairs with correlation above the threshold (P.maxWavCor) is automatically merged.
    * [[post_merge_wav_()]]: Apply automated merging based on the waveform similarity
    * [[S_clu_position_()]]: Compute cluster positions by computing the center of mass
    * [[S_clu_quality_()]]: Compute the cluster quality scores