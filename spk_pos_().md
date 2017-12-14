This function computes the center of mass position for spiking events using the site positions weighted by the squared feature value (e.g. PCA scores). 

# Syntax
* mrPos_spk = spk_pos_(S0, trFet_spk)

# Input
* [[S0]]: [[Master struct (S0)]]
* [[trFet_spk]]: Clustering features for each spiking events (nFet x nSites_fet x nSpikes: single)

# Output
* mrPos_spk: x and y coordinates for the spike center of mass (nSpikes x 2: single)
