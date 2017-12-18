Density peak clustering proposed by [Rodriguez and Laio, Science 2014](http://science.sciencemag.org/content/344/6191/1492)

DPCLUS algorithm computes the density and distance parameters for each event using their spatiotemporal neighbors. Density (=rho) is computed by counting the number of neighbors within a [[cut-off distance (dc)|calc_dc2_()]]. Distance to the nearest neighbor (delta) having a greater density value is stored, as well as the index of the nearest neighbor. Euclidean distances are computed between a pair of spiking events which occurred close in space and time ([[P]].[[nTime_clu]]). GPU is used to significantly speed up the computation (~70x of CPU). Events at the density peaks are identified by searching for outliers in the density (rho) vs. distance (delta) plot, and the cluster memberships are first assigned to the peak-density events and recursively copied to their nearest neighbors until all events are assigned (gradient descending). For a spiking event having the peak amplitude at site K and the second peak at site L, its spatial neighbors include events that have the peak amplitude at sites K or L. Since the nearest neighbor can exist at a different site, the membership assignment can globally propagated to all sites. This heuristic can track units that are drifting between multiple sites.

![](http://eric-yuan.me/wp-content/uploads/2014/06/1111.png)

JRCLUST extracts the density peaks by detrending the rho-delta plot [[detrend_local_()]] and applying the density threshold ([[P]].[[rho1_cut]]) and distance threshold ([[P]].[[delta1_cut]]). 

![](https://github.com/JaneliaSciComp/JRCLUST/blob/master/img/rho_delta_plot.png)


See also: [[sort_()]]