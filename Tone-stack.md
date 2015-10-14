##Background
The tonestack is the main interface to tweak the overall tone of a guitar amplifier. The classical Fender-type tonestack has three controls
- Bass (low frequency punch)
- Mid (midrange attack)
- Treble (high frequency crunch and presence)

The electrical network is quite simple considering its sonic performance. It consists of three caps, a resistor and the three pots plus the volume pot.

![circuit](https://raw.githubusercontent.com/kaktus3000/HighGain/master/documentation/tonestack/circuit.png)

##Simulation
An analytical solution for the discrete transfer function of the basic tonstack network can be found in [Yeh06](https://ccrma.stanford.edu/~dtyeh/papers/yeh06_dafx.pdf). This solution is based on the bilinear transform of the analytical frequency domain solution, yielding a 3rd order IIR filter. The resistor R5 was considered to have infinite impedance.

Even though the bilinear transformation into the discrete domain is somewhat inferior, strong deviations to continuous time are only evident close to fs/2. Since the actual guitar signal is strongly dampened by the speaker above 6kHz or so, flaws in the domain transformation won't make it to the ear.

The mathematical derivation was improved upon by also considering the resistor R5, which makes formulae a lot more involved. The [wxMaxima script](https://raw.githubusercontent.com/kaktus3000/HighGain/master/documentation/tonestack/tonestack.wxm) is available. The modified IIR filter is still of 3rd order since the number of caps did not change.