## [[Master struct (S0)]]

dimension of spike features.  [[nFeatures]] x `nPositions` x nSpikes.

`nPositions`: Number of possible center positions. JRCLUST uses `nPositions`=2. For each spiking event, peak site is stored in [[S0]].[[viSite_spk]] and second peak site is stored in [[S0]].[[viSite2_spk]].

# See also
[[trWav2fet_()]]