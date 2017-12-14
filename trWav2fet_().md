Extract clustering features from given spike waveforms (`tnWav1_spk`) according to the specified feature ([[P]].[[vcFet]]). Multiple features that are supported by JRCLUST are described [[here|vcFet]].

# Syntax
* [`mrFet1`, `mrFet2`, `mrFet3`, `trWav2_spk`] = trWav2fet_(`tnWav1_spk`, [[P]])
* [`mrFet1`, `mrFet2`, `mrFet3`, `trWav2_spk`] = trWav2fet_(`tnWav1_spk`, [[P]], `nSites_spk`, `viSite2_spk`)

# Input
* tnWav1_spk: Filtered spike waveforms ([[nSamples_spk]] x [[nSites_spk]] x nSpikes: int16).
* P: [[Parameters struct (P)]]
* nSites_spk: Number of sites to extract spikes (optional, default: [])
* viSite2_spk: List of sites to use to compute local CAR (optional, default: [])

# Output
* mrFet1: First feature (nFeatures x nSpikes)
* mrFet2: Second feature (nFeatures x nSpikes)
* mrFet3: Third feature (nFeatures x nSpikes)
* trWav2_spk: Spike waveforms after subtracting local CAR ([[LCAR]])

# Operations
* [[spkwav_car_()]]: Subtract local CAR from the spike waveforms