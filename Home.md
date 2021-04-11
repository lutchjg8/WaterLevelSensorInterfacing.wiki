Welcome to the WaterLevelSensorInterfacing wiki!

Steps for this project:
1. Determine how the sensors work.
2. Interface with Arduino and use simple example code to get them working.
3. Determine the accuracy of the sensors.
4. Demos of the sensors working.

**How They Work:**

Water Level Sensor- The water level sensor works as a variable resistor, much like a potentiometer. The ten exposed copper traces are composed of 5 ground and 5 sense traces. The sense traces are pulled-up from a pull-up resistor when no water is in contact with the sensor, but when the sensor is dipped in water, the sense traces are shorted to the ground traces and form a variable resistor. This value changes as the water level rises on the sensor and they are used to calculate a voltage is the output of this sensor. These voltage values can be used to set thresholds to determine how high the water level is on the sensor.

Water Flow Sensor- The water flow sensor was unique because it works as a hall effect sensor. The hall effect states that when a magnetic field is induced across a conducting material, a voltage can be calculated as a function of the magnetic flux. So the sensor consists of a hall effect sensor, magnet and rotating turbine wheel to create this scenario. The sensor outputs pulses for a certain amount of water that turns the turbine a revolution and these pulses are used to calculate flow rate and amount of water that has flown through.

**Interfacing with Arduino:**

Samples of code are provided to show how the sensors were interfaced with the Arduino to use their outputs to determine water level and flow. One thing to note is the water level sensor used an analog signal because we wanted to be able to look at the different output values to determine thresholds. The water flow uses a digital pin because we want to determine the pulses that are generated from the sensor and this can be done using a digital signal. 

**Accuracy**

As stated before, the goal was to run tests and see how accurate these sensors can be. 

**Demos**

Here are two links showing experiments with each of the sensors

https://youtu.be/fFlHe_DR0ks

https://youtu.be/hbNOESGPW2k