# Welcome to the PhasePApy wiki!

+ [Examples](https://github.com/austinholland/PhasePApy/wiki/Examples#phasepapy-examples)
+ [Help](https://github.com/austinholland/PhasePApy/wiki/Help#phasepapy-help)

## Introduction
The PhasePApy (Chen and Holland, 2016) has two sub-packages: the PhasePicker and Associator, aiming to identify phase 
arrival onsets and associate them to phase types respectively. The PhasePicker and Associator 
can work jointly or separately. Three autopickers are implemented in the PhasePicker 
sub-package: the frequency band picker 
([FBPicker](https://github.com/austinholland/PhasePApy/wiki/FBPicker#fbpicker)), the 
Akaike Information Criteria (AIC) function derivative picker 
([AICDPicker](https://github.com/austinholland/PhasePApy/wiki/AICDPicker#aicdpicker)), and 
the kurtosis picker ([KTPicker](https://github.com/austinholland/PhasePApy/wiki/KTPicker#ktpicker)). 
The FBpicker is a modified method from Lomax et al. (2012). The FBpicker automatically 
adapts to instrumentation sampling rate and no need to specify triggering threshold for P- 
or S-waves. The AICDpicker uses the derivation of the AIC function to determine the 
characteristic function (Sleeman and van Eck, 1999; Maeda, 1985). The KTpicker in the 
PhasePicker is a kurtosis-based picker (Saragiotis et al., 2002; Panagiotakis et al., 2008). 
There are two associators included in the Associator sub-package: the 1D and 3D 
[Associator](https://github.com/austinholland/PhasePApy/wiki/Associator), 
which determine phase types for picks can best fit potential earthquakes by minimizing root 
mean square (RMS) residuals of the misfits. Both two associators use travel-time look up 
tables to determine the best estimation of the earthquake location and evaluate the phase type 
for picks.

This program is developed to leverage the growing number of scientific libraries being written in Python mostly notably Obspy (Beyreuther et al., 2010). The choice of making our algorithms compatible with Obspy means that all data formats and ac- cess methods supported by Obspy are naturally supported, such as SEED, MiniSEED, SAC, SEGY, and etc. The other libraries on which Obspy and our algorithms rely are invaluable Numpy (Oliphant, 2007), Scipy (Jones et al., 2001), and Matplotlib (Hunter, 2007).

The PhasePApy uses those open libraries to implement the picker routines. The
PhasePicker requires the Python libraries Obspy, Numpy, and Scipy, maybe Mat- plotlib if the user need visualize the performance. The Associator requires several open libraries and modules for the processing such as Numpy, Sqlalchemy, datetime, operator, itertools, and search, maybe more modules for plotting (check plot modules in Associator sub-package if necessary). This documentation provides two examples to demonstrate how to tune the parameters in these two packages. The code is colored in green, output in blue, and parameter description in red.

##References
Beyreuther, M., R. Barsch, L. Krischer, T. Megies, Y. Behr, and J. Wassermann (2010), Obspy: A python toolbox for seismology, Seismological Research Letter, 81(3), 530–533.

Chen,C., and A. A. Holland, (2016). PhasePApy: A Robust Pure Python Package for Automatic 
Identification of Seismic Phases, Seismological Research Letters, 87(6), DOI: 10.1785/0220160019.

Hunter, J. D. (2007), Matplotlib: a 2d graphics evironment, Computing in Science and Engineering, 9(3), 90–95.

Jones, E., E. Oliphant, and P. Peterson (2001), Scipy: Open source scientific tools for python, http://www.scipy.org.

Lomax, A., C. Satriano, and M. Vassallo (2012), Automatic picker developments and optimization: Filterpicker—a robust, broadband picker for real-time seismic mon- itoring and earthquake early warning, Seismological Research Letter, 83(3), 531– 540.

Maeda, N. (1985), A method for reading and checking phase times in autoprocessing system of seismic wave data, Journal of the Seismological Society of Japan, 38(2), 365–379.

Oliphant, T. E. (2007), Python for scientific computing, IEEE Compuing in Science and Enginerring, 9, 10–20.
Panagiotakis, C., E. Kokinou, and F. Vallianatos (2008), Automatic p-phase picking based on local-maxima distribution, IEEE Transactions on Geoscience and Remote Sensing, 46(8), 2280–2287.

Saragiotis, C. D., L. J. Hadjileontiadis, and S. M. Panas (2002), Pai-s/k: A robust automatic seismic p phase arrival identification scheme, IEEE Transactions on Geo- science and Remote Sensing, 40(6), 1395–1404.

Sleeman, R., and T. van Eck (1999), Robust automatic p-phase picking: an on-line implementation in the analysis of broadband seismogram recordings, Physics of the Earth and Planetary Interiors, 113(1), 265–275.