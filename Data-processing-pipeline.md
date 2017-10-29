spikesort_: detect spikes and sort
  detect_: detect spikes, extract features and write to files (_jrc.mat, _spkfet.jrc, _spkwav.jrc, _spkraw.jrc)
    file2spk_: load recordings from file(s) and for each memory loading, detect spikes and extract features
    spk_pos_: Compute spike positions      
    save S0 (master struct) to _jrc.mat file

  sort_