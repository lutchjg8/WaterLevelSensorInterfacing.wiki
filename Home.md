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

Samples of code are provided to show how the sensors were interfaced with the Arduino to use their outputs to determine water level and flow. One thing to note is the water level sensor used an analog signal because we wanted to be able to look at the different output values to determine thresholds. The water flow uses a digital pin because we want to determine the pulses that are generated from the sensor and this can be done using a digital signal. Each sensor has the same pin configurations, gnd, power and signal. 

**Accuracy**

As stated before, the goal was to run tests and see how accurate these sensors can be. 

I tested the accuracy of the flow sensor by using the total amount of water as a measurement. Using the equation litres = Q*time_elapsed/60, where Q is the flow rate and the time elapsed is in seconds. Now, since I was conducting these tests by hand the flow rate definitely varied, so I took an average of the flow rate values recorded over the total time and used this as the "steady" flow rate. In the video below, I poured 250 mL through the sensor and the average flow rate was calculated as 0.4116 L/min and the total time elapsed was about 30 seconds. So, multiplying these values together and dividing by 60, the total amount of water calculated by the sensor was about 0.206 L or 206 mL. Since I was pouring by hand I thought this would be the best way to test the accuracy and the calculated value was actually not too far off from the actual amount of water, so with a more steady flow rate, I think this sensor can be fairly accurate to determine the flow rate and amount of water passed through the sensor.

Several factors had to be considered when working with the water level sensor. The sensor measures outputs from where water comes in contact with the traces and water does not form a straight line across a container. It forms a concave meniscus so there is slight variations where on the sensor the water actually comes into contact with, however the sensor is very sensitive and will output different values for the slightest movements so this property of water wouldn't impact real world uses of this sensor too much but in this case it could have an impact. A test for accuracy that I conducted was that I wanted to determine exactly when the water level was at the midway point of the copper traces. I measured the midpoint of the traces to be about 1.8 cm and I marked this on the sensor and submerged it in water up to that mark. I took the average of the values outputted and used that as my threshold to determine when the water was at that level. This could be done at any point on the sensor and will work if calibrated correctly. Other things to consider for calibration, the sensors differ, I tested out several different sensors that were identical and they all had different values for levels on the sensor in the same glass of water. Another thing is water impurities, the sensor works only with water that can be conductive and it's the impurities in water that make it conductive. Pure water will not work with this sensor and different levels of impurities will have an effect on the output threshold values. Finally, securing the sensor to the container instead of dipping it in by hand will give optimal results. 

**Demos**

Here are two links showing experiments with each of the sensors

https://youtu.be/fFlHe_DR0ks

https://youtu.be/hbNOESGPW2k