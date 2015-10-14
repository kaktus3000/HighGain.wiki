##Basic circuit

The saturation circuit defines the sharpness and clarity of solid state audio circuits. The circuit can be wired in different flavors:
- non-inverting saturation
- inverting saturation
- noise suppressor

The basic inverting circuit is shown below:

![schematics inverting saturator](https://raw.githubusercontent.com/kaktus3000/HighGain/master/documentation/saturator/saturator_inverting.png)

The 1k resistor and 100k pot set the gain for this circuit according to the basic non-inverting op amp circuit:

G = R15 / R13

In the circuit shown a maximum gain of 100 or 40dB is possible.
Saturation occurs when the voltage drop in R15 reaches the forward voltage of the diodes. The maximum output voltage of the circuit shown is dependent on characteristics of the diodes used, here it will be about 2 volts.

##Simulation
Since the diodes are wired symmetrically, saturation will center about the bias voltage. The positive quadrant of the static transfer function is shown below, with varying feedback resistor value (as per pot).

![saturation diagram](https://raw.githubusercontent.com/kaktus3000/HighGain/master/documentation/saturator/diagram.png)

At low voltages the circuit behaves linearly and gradually changes behaviour toward a limiter. This characteristic is called "soft knee".

The main task of the saturation simulation is to calculate the current distribution across the diodes and the parallel pot. An iterative solver searches for the diode current to satisfy boundary conditions of both the diode and resistor branch of the feed back network.