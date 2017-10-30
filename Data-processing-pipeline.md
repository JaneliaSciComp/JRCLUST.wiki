# [[makeprm_()]]: create a parameter file
* parse input
* [[create_prm_file_()]]: auto-generate a parameter file from a .meta text file (or binary header or user input).

# [[spikesort_()]]: detect spikes and sort
* [[detect_()]]: detect spikes, extract features and write to files (_jrc.mat, _spkfet.jrc, _spkwav.jrc, _spkraw.jrc)  
    * [[file2spk_()]]: load recordings from file(s) and for each memory loading, detect spikes and extract features  
    * [[spk_pos_()]]: Compute spike positions        
    * save S0 (master struct) to _jrc.mat file  
* [[sort_()]]: sort spikes
* [[describe_()]]: describe spike sorting output

# [[manual_()]]: visualize the sorted units (or clusters)  
* load from file