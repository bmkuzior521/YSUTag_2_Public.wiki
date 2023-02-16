## Setting Sensor's Sleep Time

It may be desired to change the default sleep time of a sensor. The BME is set to 1 sec. sleep, ADXL 1 sec, and AD5941 is 30 sec by default.

Depending on the usage case, it may be needed to adjust these times. This can be done in Code Composer Studio. Navigate to the Application folder and then open the folder for the sensor you want to change. From there open the driver folder and then open XXX_sensorDriver.c. This file manages the sensor read during its task. The last line in the read function call tasksleep(). Adjust the time in this function, the unit is microseconds. 

## Bluetooth Connection Errors

Sometimes, issues occur with connecting to the device via Bluetooth. This can be resolved usually by this method
1. Remove the Battery from the Sensor Tag
2. Close the phone app
3. Replace the Battery
4. Open the phone app
5. Try to connect