
# FBPicker
 
phasepapy.phasepicker.fbpicker	
 
## Modules
      	 	
+ obspy.core.ascii
+ obspy.core.compatibility
+ copy
+ obspy.core.event
+ obspy.core.event_header
+ obspy.core.json
+ math
+ matplotlib
+ bumpy
+ matplotlib.pyplot
+ obspy.core.quakeml
+ obspy.core.scripts
+ obspy.core.stream
+ obspy.core.trace
+ obspy.core.utcdatetime
+ obspy.core.util

 
## Classes
      	 	
+ FBPicker
+ FBSummary
 
## class FBPicker
   	FBpicker is designed to make picks based on the energy ratio of filtered data.
 
 
This is a pure python implementation of FBpicker it might be more efficient to wrap the 
original c-code with swig, but it appears to be more complex than necessary. It uses 
obspy and numpy to implement the picker routines. 
 
FBpicker could be used separately just for picking picks. Also the Associator can 
follow to associate the picks with phase types.
 
### Methods defined here:
**__init__(self, t_long=5, freqmin=1, corner=1, perc_taper=0.1, mode='rms', t_ma=20, nsigma=6, t_up=0.78, nr_len=2, nr_coeff=2, pol_len=10, pol_coeff=10, uncert_coeff=3)**

Parameter description:
`  t_long       : the time in seconds of moving window to calculate CFn of each bandpass filtered data`
  `freq_min     : the center frequency of first octave filtering band`
  `cnr          : corner order of bandpass filtering`
  `t_ma         : the time in seconds of the moving average window for dynamic threshold`
  `n_sigma      : controls the level of threshold to trigger potential picks`
  `t_up         : the time in seconds not allowed consecutive pick in this duration`
  `mode         : two options: standard deviation (std) or root mean square (rms)`
  `nr_len       : noise ratio filter window length before and after potential picks used to calculate standard deviation `
  `nr_coeff     : control threshold level to determine if remove the pick by comparing std or rms on both sides of each potential pick  `
  `pol_len      : window length in samples to calculate the standard deviation of waveform before the picks`
  `pol_coeff    : determine if declare first motion as 'Compression' or 'Dilation' by comparing the first local extreme value after pick and standard deviation in previous window`
  `uncert_len   : window length in time to calculate the rms of the CF before the picks, we make it as long as t_ma`
  `uncert_coeff : control the floating level based on the noise of CF`

**picks(self, tr)**

Make picks, polarity, snr, and uncertainty.
 
## class FBSummary
   	The class summarizes all bands CFn, threshold level, cleans the false picks, determines uncertainty, polarity 
and plots band filtered data, statistics for each band, and CF.
 
### Methods defined here:
**__init__(self, picker, tr)**

**pick_ident(self)**

Clean false picks and Make picks.

**plot_bandfilter(self)**

Plot bandpass filtered data BF for each band.

**plot_statistics(self)**

Plot CFn for each band.

**plot_summary(self)**

Plot CF.

**polarity(self)**

Determine polarity for declared picks.

**threshold(self)**

Control the threshold level with nsigma.

**uncertainty(self)**

Uncertainty is determined based on the noise level of CF.
winlen(self, index, trigger_ptnl, filter_length, t, dt)
Determine the filter window length. If the time difference between two picks is less 
than window length, use the picks interval as window.
