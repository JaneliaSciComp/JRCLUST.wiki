Unit waveform correlation matrix (nClu x nClu: single)

* Symmetric matrix
* Correlation coefficient of the unit waveforms are computed. 
* For a pair of unit, max. correlation is found by applying time shift up to the refractory period ([[P]].[[spkRefrac_ms]]).
* If [[P]].[[fDrift_merge]]==1, three mean waveforms are computed according to the spike depth and maximum of the 3x3 correlation matrix is taken.