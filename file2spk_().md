For each loading loop, load recording file(s) to RAM and perform spike detection and feature extraction by calling [[wav2spk_()]].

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