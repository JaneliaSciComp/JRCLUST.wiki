Load data file to RAM in multiple memory loading cycles to deal with large files exceeding the RAM size. Pass the raw traces to [[wav2spk_()]] and collect raw and filtered spike waveforms, and low-dimensional features. 

# Syntax
* [[S0]] = file2spk_([[P]])
* [[S0]] = file2spk_([[P]], viTime_spk, viSite_spk)
    * If spike time (viTime_spk) and site (viSite_spk) are already known.

# Output files
* _spkwav.jrc: spike filtered waveform, format: (dimm:S0.dimm_wav, int16)
* _spkraw.jrc: spike raw waveform (dimm:S0.dimm_raw, int16)
* _spkfet.jrc: spike feature (dimm:S0.dimm_fet, single)

see also: write_spk_

# Dependencies
* [[bytesPerSample_]]
* [[disperr_]]
* [[exist_file_]]
* [[file_trim_]]
* [[filter_files_]]
* [[filter_spikes_]]
* [[fopen_]]
* [[get0_]]
* [[get_]]
* [[ifeq_]]
* [[load_file_]]
* [[load_file_preview_]]
* [[makeStruct_]]
* [[multifun_]]
* [[plan_load_]]
* [[set0_]]
* [[subsDir_]]
* [[wav2spk_]]
* [[write_spk_]] 