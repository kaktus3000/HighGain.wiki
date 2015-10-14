##Introduction
Cabinet simulation is usually based on impulse response filters. Theory provides IIR and FIR filters, FIR filters are computationally more efficient due to the parallel multiplication scheme used. Another useful property of FIR filters is that they resemble a wave file of the actual impulse response and can be recorded as such.

##Data Acquisition
For simulation the actual hardware (Vintage 30 speaker cab and SM57 mic obviously) was measured using an impulse generator. To actually record anything useful, a lot of mic gain has to be applied. The impulse consisted of a 10us pulse of 40 volts.

A recorded impulse reponse waveform is shown below
![recorded waveform](https://raw.githubusercontent.com/kaktus3000/HighGain/master/documentation/fir/recorded.png)

The frequency response can be determined by FFT, but can also be derived by actually running the FIR on sine waves generated for several frequencies and calculating the RMS value. actually running the filters provides a somewhat higher resolution and needs less brainpower.
![derived spl graph](https://raw.githubusercontent.com/kaktus3000/HighGain/master/documentation/fir/recorded_spl.png)

Comparison to the frequency responses provided by the manufacturers of speaker and mic shows an almost perfect match in midrange and high frequency response. Differences in the high mid range around 3kHz may be caused due to membrane partials not recorded by the closely placed mic. The boosted low frequency range due to the proximity effect is clearly shown.

The figure below displays the addition of manufacturer frequency response graphs for speaker and mic.
![manufacturer data](https://raw.githubusercontent.com/kaktus3000/HighGain/master/documentation/fir/manufacturer.png)