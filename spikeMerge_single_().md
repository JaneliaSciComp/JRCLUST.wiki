Merge spikes for a given channel by keeping only the local extrema within the spatiotemporal limits set by [[P]].[[spkRefrac_ms]] and [[P]].[[maxDist_site_um]].

# Syntax
* [viSpkA, vrSpkA, viSiteA] = spikeMerge_single_(viSpk, vrSpk, viSite, iSite, P)

# Input
* viSpk: Spike times
* vrSpk: Spike amplitudes
* viSite: Spike sites
* iSite: Site to perform merging
* P: [[Parameters struct (P)]]

# Output
* viSpkA: Peak spike times
* vrSpkA: Peak spike amplitudes
* viSiteA: Peak spike times

# Operations
* For each spike
    * Find neighboring spikes using [[findRange_()]]
    * Remove the spike if its amplitude is less than its neighbors