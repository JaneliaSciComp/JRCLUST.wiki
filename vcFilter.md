## [[Parameters struct (P)]]

Filter setting (string). Select one of the following option

* 'ndiff': differentiation filter using P.[[nDiff_filt]] order. 
    * Convolves with [1,2,-2,-1] if [[nDiff_filt]]==2
    * Convolves with [1,1,2,-2,-1,-1] if [[nDiff_filt]]==3
    * Performed by [[ndiff()_]].
* 'sgdiff': Savitzky-Golay differentiation filter using P.[[nDiff_filt]] order 
* 'bandpass': Band-pass filter using filtfilt function (forward-backward). Infinite impulse response filter
    * P.[[freqLim]] sets the frequency limit in Hz. For example, [300, 6000] filters from 300-6000 Hz.
    * P.[[filtOrder]] sets the filter order (default: 3)
    * Elliptical filter is used if P.[[fEllip]]==1, and Butterworth filter is used otherwise
* 'fir1': Finite impulse response filter
    * P.[[freqLim]] sets the frequency limit in Hz. For example, [300, 6000] filters from 300-6000 Hz.
* 'user': User-specified filter is used. Convolved with a user-supplied kernel P.[[vnFilter_user]].
* 'none': No filter is used