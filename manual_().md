# Manual sorting GUI
* Manual verification and correction can be carried out using GUI tool ("manual" command, see [[manual_()]]). The GUI tool is comprised of nine linked views that are interactively updated by user actions. 
* [[plot_FigPos_()]]: Plot or update the position view (spike waveforms arranged by the site positions)
* [[plot_FigMap_()]]: Plot or update the color-coded activity map on the probe site layout
* [[plot_FigWav_()]]: Plot or update the average unit waveform view
* [[plot_FigTime_()]]: Plot or update the amplitudes vs. time view
* [[plot_FigProj_()]]: Plot or update the 2D projection view
* [[plot_FigWavCor_()]]: Plot or update the waveform correlation matrix
* [[plot_FigHist_()]]: Plot or update the ISI histogram 
* [[plot_FigIsi_()]]: Plot or update the [ISI return map](https://en.wikipedia.org/wiki/Poincar%C3%A9_map) (previous ISI vs. next ISI).
* [[plot_FigCorr_()]]: Plot or update the spike timing cross-correlation view
* [[plot_FigRD_()]]: Plot the Rho-Delta plot (Rodriguez-Laio) and identify the cluster centers that exceeds the cluster detection threshold

# Syntax
* manual_([[P]], vcMode)

# Input
* [[Parameters struct (P)]]
* vcMode: Run mode. Choices: 'normal' (default) or  'debug'

# Operations
* [[plot_FigPos_()]]: Plot or update the unit position view (spike waveforms arranged by the site positions)
  * [[plot_unit_()]]: Plot unit waveforms
* [[plot_FigMap_()]]: Plot or update the color-coded activity map on the probe site layout
* [[plot_FigWav_()]]: Plot or update the average unit waveforms
* [[plot_FigTime_()]]: Plot or update the amplitudes vs. time view
* [[plot_FigProj_()]]: Plot or update the 2D projection view
* [[plot_FigWavCor_()]]: Plot or update the waveform correlation matrix
* [[plot_FigHist_()]]: Plot or update the ISI histogram 
* [[plot_FigIsi_()]]: Plot or update the [ISI return map](https://en.wikipedia.org/wiki/Poincar%C3%A9_map) (plots previous ISI vs. next ISI).
* [[plot_FigCorr_()]]: Plot or update the spike timing cross-correlation view
* [[plot_FigRD_()]]: Plot the Rho-Delta plot (Rodriguez-Laio) and identify the cluster centers that exceeds the cluster detection threshold