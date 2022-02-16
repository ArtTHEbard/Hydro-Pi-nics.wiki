# Programming the Float Sensor

The float sensor is a small, waterproof sensor that we will be using to give readings about the water level in the basin. It sends out a boolean value based on the angle of the sensor arm. 
### Hardware
* Using a combination of female to female and male to male ribbon cables, I connected the float sensors two pins to the Pics pin 14 and 16(Ground). 

### Programming
My current code package for testing the senor:
```
import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO. BCM) GPIO.setup (23, GPIO.IN, pull_up_down=GPIO. PUD_UP)
while True:
   input_state = GPIO. input (23 ) 
   if input_state False:
      print('Water Low')
time.sleep(0.2)
```

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/PXL_20220212_182122083.MP.jpg)

### MyCodo Configuration
In the Mycodo software, navigate to the Setup --> Input. In the Select Input dropdown, select "Raspberry Pi: GPIO State Sensor". 

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/inputs.png)

Once the Input adds to the list, select the cog icon and input the following settings.

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/settings.png)

Select the Data Tab and Navigate to the default dashboard or the dashboard you created.  Select Add Widget. Enter the following Widget settings, and select Apply. 

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/Dash.png)