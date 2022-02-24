## Configuration
This sensor is used to measure the flow of water running through the system and to ensure that water is constantly flowing, which is crucial to the operation of the hydroponic system. 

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