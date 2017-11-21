Performs filering, common-average-referencing (CAR), spike detection, waveform and feature extraction for a given memory block. Called by [[file2spk_()]] function. Recording traces before ("mnWav1_pre") and after ("mnWav1_post") the loading blocks are provided to remove the edge effect by processing overlapping time segments.

# Syntax
* [tnWav_spk_raw, tnWav_spk, trFet_spk, miSite_spk, viTime_spk, vnAmp_spk, vnThresh_site, fGpu] = wav2spk_(mnWav1, vrWav_mean1, P, viTime_spk, viSite_spk, mnWav1_pre, mnWav1_post)  

# Input
* mnWav1: Raw spike waveforms (nSamples_load x nSites: int16)
* vrWav_mean1: Mean across sites
* P: [[Parameters struct (P)]]
* [[viTime_spk]]: Spike timing (default: [])
* [[viSite_spk]]: Spike sites (default: [])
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
* [[fft_clean()]]: Perform adaptive notch filter in the frequency domain if P.[[fft_thresh] > 0.
* [[filt_car_()]]: Filter (P.vcFilter) and apply common average referencing (P.vcCommonRef).
* [[car_reject_()]]: Reject spike detection if average across sites exceeds certain threshold (P.[[blank_thresh]]).
* [[detect_spikes_()]]: Detect spikes using a detection threshold (P.[[qqFactor]]).
    * [[spikeDetectSingle_fast_()]]: Perform spike detection for each site using GPU (if P.[[fGpu]]==1)
    * [[spikeMerge_()]]: Merge spikes detected at multiple neighboring sites using multiple CPU cores. [[P]].[[spkRefrac_ms]] and [[P]].[[maxDist_site_um]] parameters define the spatiotemporal limit. If larger spikes are detected within the limit, weaker spikes are removed.
* [[mn2tn_wav_()]]: Extract spike waveforms from a list of specified site (viSite_spk) and time (viTime_spk)
* [[trWav2fet_()]]: Extract spike features from the supplied spike waveforms (see P.vcFet)
