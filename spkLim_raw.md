Range of the spike timing index.  
if [[P]].[[spkLim_raw_ms]] is set, [[P]].[[spkLim_raw]] = round([[P]].[[spkLim_raw_ms]] * [[P]].[[sRateHz]])  
else, [[P]].[[spkLim_raw]] = [[P]].[[spkLim]] * [[P]].[[spkLim_raw_factor]]

See also: [[Parameters struct (P)]]