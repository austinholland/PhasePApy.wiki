# PhasePApy Examples
All examples will run from a clone of PhasePApy.  You simply go to the examples directory
and run the python scripts.  You must of course have the required libraries.  The examples
have been tested using python3, but have not been verified using python2 yet.

```cd examples```

## Picker Examples

### FBPicker Example
```python example_fbpicker.py```

This example uses data for an earthquake in Oklahoma with waveform data downloaded from IRIS.  It demonstrates
establishing a picker object that can be applied consistently to multiple channels of data.
The example creates 3 plots for each channel of data.  You can turn off particular plots by
commenting out the appropriate lines of code.

![CF and pick](https://github.com/austinholland/PhasePApy/wiki/images/figure_fbpicker.png)

```scnl: CROK.HHZ.OK.
picks: [UTCDateTime(2016, 6, 9, 11, 15, 34, 710000)]
polarity: ['D']
signal to noise ratio: [ 26.6]
uncertainty: [ 0.02]
...```

### AICDPicker Example
Uses the vertical channel for the same data used in the FBPicker example.

'''python example_aicpicker.py```

### KTPicker Example
Uses the vertical channel for the same data used in the FBPicker example.

```python example_ktpicker.py```

## Associator Examples
Because the associator requires additional software to calculate travel-time tables, we have
included a data directory that includes travel-time tables, and the associated data for the
example event in the SRL paper.