![](https://github.com/JaneliaSciComp/JRCLUST/blob/master/img/ui_preview.png)

# Menu
## File
* Save to sample_sample.prm
* [E]xport to workspace
* Save spike detection threshold

## Edit
* Bad site threshold
* Spike detection threshold
* Filter mode: Select from below:
    * ndiff
    * bandpass
    * sgdiff
    * user
* Reference mode: Select from below:
    * none: no reference signals are subtracted
    * mean: mean across sites are subtracted from each site (excluding bad sites)
    * median: median across sites are subtracted from each site
* Common reference threshold
* [[FFT cleanup]] threshold: 0 to disable; 10 (recommended, [[MAD]] unit) if you see significant narrow-band noise contaminations

## View
* Display time range (s): Specify the time duration to display.
* Display site range: Specify the range of site numbers to display.
* Show raw traces [F]: Toggles between "filtered" and "raw" traces. Keyboard shortcut: 'F'.
* Show spike [T]hreshold: Show the spike threshold as a dashed magenta line for each channel.
* Hide [S]pikes: Toggles between "Show" and "Hide" spikes. Keyboard shortcut: 'S'.
* Hide [G]rid: Toggles between "Show" and "Hide" grids. Keyboard shortcut: 'G'.
* Site view: Select from below:
    * Site correlation
    * Spike threshold
    * Event rate (Hz)
    * Event SNR (median)
* Reference view: Select from below:
    * original
    * binned
* Frequency scale: Select from below:
    * Linear
    * Log