# JRCLUST Command listing
>jrc command arg1 arg2 ...

## Documentation and help
[[help]]: Display a help menu or open a manual page (jrc help command-name)

[[wiki]]: Open a Wiki webpage on GitHub.com or a specific page (jrc wiki command-name)

[[doc]]: Open a PDF manual

[[version]]: Display the version number and the updated date

[[about]]: Display about information

## Main commands
[[edit]]: Edit .prm file currently working on
[[clear]]: Clear cached memory (jrc clear) or previously generated output (jrc clear myparam.prm)

    '  jrc spikesort myparams.prm';
    '    Run the whole suite (spike detection and clustering) ';
    '  jrc detect myparams.prm';
    '    Run spike detection and extract spike waveforms';
    '    Output files: _jrc.mat, _spkwav.jrc (filtered spike waveforms), _spkraw.jrc (raw spike waveforms), _spkfet.jrc (features)';
    '  jrc sort myparams.prm';
    '    Cluster spikes (after spike detection)';
    '    Output files: _jrc.mat';
    '  jrc auto myparams.prm';
    '    Recluster spikes after updating post-clustering paramters';
    '  jrc download sample';
    '    Download sample data from Neuropix phase 2 probe';
    '  jrc probe {myprobe.prb, myparams.prm}';
    '    Plot probe layout'; 
    '  jrc makeprm myrecording.bin myprobe.prb';
    '    create a new parameter file based on the default template file (default.prm) and probe file';
    '  jrc makeprm myrecording.bin myprobe.prb mytemplate.prm';
    '    create a new parameter file based on the specified template file and probe file';    
    '  jrc traces myparams.prm';
    '    Displays raw trace';                
    '  jrc describe myparams.prm';
    '    Display information about a clu dataset ';
    '  jrc manual myparams.prm';
    '    Run the manual clustering GUI ';
    '  jrc auto-manual myparams.prm';
    '    Run the auto clustering and do the manual clustering next';        
    '  jrc plot-activity myparams.prm';
    '    Show firing rate as a function of time and depth';         
    '  jrc verify myparams.prm';
    '    Compares against ground truth file (_gt.mat)';
    '  jrc drift myparams.prm';
    '    Visualize drift.';       
    '  jrc plot-rd myparams.prm';
    '    Rho vs. Delta plot used in DPCLUS clustering (Rodriguez-Laio).';      
    '  jrc batch myparam.batch (command)';
    '    Batch process list of prm files';         
    '  jrc batch myparam.batch template.prm';
    '    Batch process list of .bin files using a template prm file';             
    '';
    '[Import and export]';
    '  jrc export myparams.prm';
    '    Export the global struct (S0) to the workspace. This is also contained in _jrc.mat output file.';    
    '  jrc export-csv myparams.prm';
    '    Export clustered information to a csv file (spike time, cluster #, max site#)';
    '  jrc export-jrc1 myparams.prm';
    '    Export to version 1 format (write to _evt.mat and _clu.mat)';
    '  jrc import-jrc1 myparams.prm';
    '    Import from version 1 format';    
    '  jrc export-imec-sync myparams.prm';
    '    Export Sync channel (uint16) to the workspace (vnSync)';            
    '  jrc export-wav myparams.prm';
    '    Export the entire raw traces (mnWav) to the Workpace';
    '  jrc export-spkwav myparams.prm (clu#)';
    '    Export spike waveforms organized by clusters to the Workspace';
    '  jrc export-spk myparams.prm';
    '    Export spike waveforms to the Workspace, sorted by the time of spike';    
    '  jrc export-spkamp myparams.prm (clu#)';
    '    Export spike amplitudes to the Workspace'; 
    '  jrc export-fet myparams.prm';
    '    Export feature matrix (trFet) and sites (miFet_sites) to the Workspace';     
    '  jrc export-prm myparams.prm (myparam_full.prm)';
    '    Export complete list of parameters to a new file.';
    '    If the second argument is omitted, the current parameter file is updated.';
    '    If some parameter values are missing, they will be copied from the default template file (default.prm).';
    '  jrc import-intan intanrec*.dat myprobe.prb';
    '    Import from intan recordings, which saved each channel as -A###.dat file in int16 format.';        
    '    Combine .dat files to a single .bin file and saves to the directory above.';
    '    Generate .prm file by combining the .bin and .prb file names (e.g. binfile_prbfile.prm).';    
    '  jrc import-nsx myrec.ns5 myprobe.prb';
    '    Imports Neuroshare format and export the analog channels to .bin file.';
    '    Generates .prm file by combining the .bin and .prb file names (e.g. binfile_prbfile.prm).';
    '';
    '[Sorting multiple files]';
    '  jrc dir myparam.prm'; 
    '    List all recording files to be clustered together (csFile_merge)';
    '  jrc traces myparam.prm';
    '    List all recording files and select which one to display';
    '  jrc traces myparam.prm File#';
    '    Direcly specify the file number to display';
    '';
    '[Developer''s commands]';
    '  jrc unit-test';
    '    Run a suite of unit teste.';       
    '  jrc update';
    '    Update code by copying from the dropbox location (specified in user.cfg or default.cfg)';
    '  jrc install';
    '    Install jrc by compiling codes';    
    '  jrc compile';
    '    Recompile CUDA code (GPU codes, *.cu)';     
    '';
    '[Experimental commands]';
    '  jrc trackdepth myparams.prm';
    '    LFP based depth tracking'            
    '  jrc syncvid myparams.prm';
    '    Synchronize video using LED blinking'; 