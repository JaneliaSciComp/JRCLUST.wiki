Filter, detect and group spikes, and extract features for each memory loading block

# Syntax
* [tnWav_spk_raw, tnWav_spk, trFet_spk, miSite_spk, viTime_spk, vnAmp_spk, vnThresh_site, fGpu] = wav2spk_(mnWav1, vrWav_mean1, P, viTime_spk, viSite_spk, mnWav1_pre, mnWav1_post)  

# Input
* mnWav1: Raw spike waveforms (nSamples_load x nSites: int16)
* vrWav_mean1: Mean across sites
* P: [[Parameters struct (P)]]
* viTime_spk: Spike timing (default: [])
* viSite_spk: Spike sites (default: [])
* mnWav1_pre: Previous traces for overlap-safe filtering and detection
* mnWav1_post: Next traces for overlap-safe filtering and detection

# Output
* tnWav_spk_raw: raw spike waveforms  
* tnWav_spk: filtered spike waveforms  
* trFet_spk: spike features  
* miSite_spk: sites centered at the (nPositions x nSpikes: int32)  
* viTime_spk: spike time  
* vnAmp_spk: peak spike amplitude at the peak site  
* vnThresh_site: spike detection threshold per site (nSites x 1: int16)  
* fGpu: flag for GPU usage. 0 if GPU use is disabled or failed.  

# Operations performed
* 