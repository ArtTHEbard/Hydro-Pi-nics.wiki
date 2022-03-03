## Configuration
This sensor is used to measure the flow of water running through the system and to ensure that water is constantly flowing, which is crucial to the operation of the hydroponic system. 

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/PXL_20220217_163049377.MP.jpg)

The following code was used to initially test the sensor before attempting an integration into Mycodo:
```
#!/usr/bin/python
import RPi.GPIO as GPIO
import time, sys, os

FLOW_SENSOR_GPIO = 14

GPIO.setmode(GPIO.BCM)
GPIO.setup(FLOW_SENSOR_GPIO, GPIO.IN, pull_up_down = GPIO.PUD_UP)

global count
count = 0

def countPulse(chennel):
        global count
        if start_counter == 1:
                count = count+1

GPIO.add_event_detect(FLOW_SENSOR_GPIO, GPIO.FALLING, callback=countPulse)

while True:
        try:
                start_counter = 1
                time.sleep(1)
                start_counter = 0
                flow = (count / 7.5)
                t = time.localtime()
                current_time = time.strftime("%H:%M:%S", t)
                print("The time is: " + current_time + " The flow is: - 
                %.3f Liter/min" % (flow))
                count = 0
                time.sleep(5)
                os.system('clear')
        except KeyboardInterrupt:
                print('\nkeyboard interrupt!')
                GPIO.cleanup()
                sys.exit()
```
After seeing that this code was successful, an integration to Mycodo was conducted. 

## Mycodo Integration (DEPRECIATED)
In order to integrate the sensor into the Mycodo Software, we navigated to the Data -> Inputs section and selected Generic Hall Flow Meter from the drop down menu.
![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/flow-input.png)
We used the following settings according to the flow sensors data chart. 
![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/flow-meas.png)
Once that configuration was complete, I went to our dashboard and added a new Gauge (Solid) widget to the dashboard. I entered the following settings into the widget configuration. 
![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/flow-settings.png)
Once this was complete, my dashboard widget accurately displayed the sensor data coming from the flow sensor. 
![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/flow%20dash.png)
