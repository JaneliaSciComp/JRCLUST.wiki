# Parameters in the probe file (.prb)
```
Supplied probe files are stored in ./prb/ folder in JRCLUST
```

`channels`: [1, nSites]	 
A channel map to translate from the site number to the recorded order. Each number corresponds to the order of appearance in the binary file. The sites are linearly arranged from the bottom to top, left to right. For example, the first element in the “channels” array corresponds to the bottom left site, the second element corresponds to the bottom right sites, the third element corresponds to the second bottom left site.

`geometry`: [nSites, 2]  
Location of each site in micrometers. The first column corresponds to the width dimension and the second column corresponds to the depth dimension (parallel to the probe shank).

`pad`: [1, 2]  
Dimensions of a rectangular recording site: [height, width] in micrometers.

`ref_sites` (optional)  
This indicates reference or disconnected sites to eliminate.

`shank` (optional for single-shank probes)  
Shank number for each site #. For example shank=[1,1,1,1,2,2,2,2] will assign site 1-4 to shank 1 and site 5-8 to shank 2.

`maxSite` (optional to set the probe-specific default setting)  
Number of neighboring sites in each direction to extract spike waveforms (see “Parameter settings” section)

`nSites_ref` (optional to set the probe-specific default setting)  
Total number of reference sites to exclude for feature extraction (see “Parameter settings” section)

`um_per_pix` (optional)  
Micrometers per center-to-center vertical site spacing
