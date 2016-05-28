Below you find a user friendly overview of the functions you can use to interact with sensors and actors or get internal status information.

Also you can view the whole documentation of the source code including the ECRobot-C-API in another way. Within the folder `/doxygen/` there is a html version `index.html`, a pdf version `refman.pdf` and a TeX version `refman.tex`. 

Of course the port IDs like `EV3_PORT_A` or `EV3_PORT_3` match the imprints on the brick.

# Servor motors

![Servo motor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/SERVO_MOTOR.gif)

Servo motor | Description
--- | ---
`S32 ecrobot_get_motor_rev(U8 port_id)` | Gets Servo Motor revolution value in degree. Wrapper of nxt_motor_get_count. <br> <br> Parameters: <br> `port_id: EV3_PORT_1, EV3_PORT_2, EV3_PORT_3, EV3_PORT_4` <br> <br> Returns: <br> Servo Motors revolution in degree
`void ecrobot_set_motor_speed(U8 port_id, S8 speed)` | Sets Servo Motor PWM value. Wrapper of nxt_motor_set_speed, but brake mode is fixed as brake. <br> <br> Parameters: <br> `port_id: EV3_PORT_1, EV3_PORT_2, EV3_PORT_3, EV3_PORT_4` <br> `speed: -100 to +100`
`void ecrobot_set_motor_mode_speed(U8 port_id, S32 mode, S8 speed)` | Sets Servo Motor brake mode and PWM value. Wrapper of nxt_motor_set_speed. <br> <br> Parameters: <br> `port_id: EV3_PORT_1, EV3_PORT_2, EV3_PORT_3, EV3_PORT_4` <br> `mode: 0(float), 1(brake)` <br> `speed: -100 to +100`
`void ecrobot_set_motor_rev(U8 port_id, S32 rev)` | Sets Servo Motor revolution value in degree. Wrapper of nxt_motor_set_count. <br> <br> Parameters: <br> `port_id: EV3_PORT_1, EV3_PORT_2, EV3_PORT_3, EV3_PORT_4` <br> `rev: Servo Motors revolution in degree`

# Sensors

![Light sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/LIGHT_SENSOR.gif)

Light sensor | Description
--- | ---
`U16 ecrobot_get_light_sensor(U8 port_id)` | Get NXT Light Sensor raw A/D data. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> A/D raw data(0 to 1023)
`void ecrobot_set_light_sensor_active(U8 port_id)` | Turn infra-red light on. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`void ecrobot_set_light_sensor_inactive(U8 port_id)` | Turn infra-red light off. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`


![Touch sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/TOUCH_SENSOR.gif)

Touch sensor | Description
--- | ---
`U8 ecrobot_get_touch_sensor(U8 port_id)` | Get Touch Sensor on/off status. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> 1(touched), 0(not touched)


![Sound sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/SOUND_SENSOR.gif)

Sound sensor | Description
--- | ---
`U16 ecrobot_get_sound_sensor(U8 port_id)` | Get Sound Sensor raw A/D data. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> A/D raw data(0 to 1023)


<img src="http://www.experimentiershop.de/images/upload/Shop/neu//Temperatursensor9749_maxi.jpg" alt="Temperature sensor" width="94" />

Temperature sensor | Description
--- | ---
`void ecrobot_init_temperature_sensor(U8 port_id)` | Initializes a port for I2C communication for Temperature Sensor. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`float ecrobot_get_temperature_sensor(U8 port_id)` | Measures and returns the current temperature value. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> The current temperature given in degrees Celsius
` void ecrobot_setResolution_temperature_sensor(U8 port_id, U8 resolution)` | Set the resolution for the measured temperature values. The internal Texas Instruments tmp275 temperature sensor can operate in different resolution modes. Lower resolution is faster. See the TEMP9BIT ... TEMP12BIT macros for more information or the official documentation. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `resolution: The resolution. Use on of the macros TEMP9BIT ... TEMP12BIT`
`U8 ecrobot_getResolution_temperature_sensor(U8 port_id)` | Returns the current resolution setting of the sensor. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> The current resolution. See the macros TEMP9BIT ... TEMP12BIT.
`void void ecrobot_term_temperature_sensor(U8 port_id)` | Terminates I2C communication used for Temperature Sensor. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`


![Ultrasonic sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/SONIC_SENSOR.gif)

Ultrasonic sensor | Description
--- | ---
`void ecrobot_init_sonar_sensor(U8 port_id)` | Init a NXT sensor port for Ultrasonic Sensor. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`S32 ecrobot_get_sonar_sensor(U8 port_id)` | Get Ultrasonic Sensor measurement data in cm. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> Distance in cm (0 to 255), -1 (failure)
`void ecrobot_get_sonar_sensor_single_shot(U8 port_id, U8 data_buffer[8])` | Set the mode of the Lego ultrasonic sensor at the specified port to ULTRASONIC_MODE_SINGLE_SHOT. After that get the range of the Lego ultrasonic sensor connected at the specified port and store it in the buffer. The sensor meassures distances from 0 to 255 in cm. If nothing is located in front of the sensor, the value will be 255. All 8 entries of the array will be values returned by the sensor. If less than 8 objects are detected, some entries will be set to 255. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `data_buffer: Buffer to store the result in`
`void ecrobot_term_sonar_sensor(U8 port_id)` | Terminate I2C used for for Ultrasonic. <br> <br> Parameters: <br> `EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`


![HiTechnic gyro sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/HiTechnicSensor.jpg)

HiTechnic gyro sensor | Description
--- | ---
`U16 ecrobot_get_gyro_sensor(U8 port_id)` | Gets Gyro Sensor raw A/D data. The sensor data has offset value (approximately 600). <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> raw A/D value
`S16 ecrobot_get_gyro_sensor_degrees(U8 port_id)` | Get the current rotation meassured by the HiTechnic gyro sensor connected at the specified port. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> The current rotation meassured by the gyro sensor, ranging from -360 degrees  to +360 degrees.


![HiTechnic acceleration sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/HiTechnicSensor.jpg)

HiTechnic acceleration sensor | Description
--- | ---
`void ecrobot_init_accel_sensor(U8 port_id)` | Initializes a port for I2C communication for Acceleration Sensor. This function should be implemented in the device initialize hook routine. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`void ecrobot_get_accel_sensor(U8 port_id, S16 buf[3])` | Gets acceleration data in three axes. The sensor meassures the acceleration on all 3 axis (X, Y and Z). This function will call sensor_accel_calibrate when called for the first time. The values returned will be relativ to 0. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `buf: Buffer to store the meassured values in (the values will be stored in the buffer in the following order: X, Y, Z)`
`void ecrobot_term_accel_sensor(U8 port_id)` | Terminates I2C communication used for Acceleraton Sensor. This function should be implemented in the device terminate hook routine. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`


![HiTechnic color sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/ColorSensor.jpg)

HiTechnic color sensor | Description
--- | ---
`void ecrobot_init_color_sensor(U8 port_id)` | Initializes a port for I2C communication for the Color Sensor. This function should be implemented in the device initialize hook routine. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`U8 ecrobot_cal_color_sensor(U8 port_id, U8 mode)` | Calibrate the HiTechnic color sensor at the specified port. To calibrate the sensor properly, this function has to be called two times. Once with mode set to CAL_WHITE (0x043) and once with mode set to CAL_BLACK (0x42). Calibration information is stored directly on the sensor and will be persistent, even if the sensor is no longer provided with power. When called with mode set to CAL_WHITE, the sensor should be located in front of a diffuse white surface at a distance of 1.5 cm. When called with mode set to CAL_BLACK, the sensor should have nothing in front of it within a distance of about 2 m. If the calibration command was received successfully, the sensors LED will blink for confirmation. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `mode: The mode to calibrate the sensor with: CAL_WHITE (0x43) or CAL_BLACK (0x42)` <br> <br> Returns: <br> 1 if the calibration was successful, 0 otherwise.
`void ecrobot_get_color_sensor(U8 port_id, S16 buf[3])` | Get the red, green and blue values (RGB) meassured by the HiTechnic color sensor at the specified port. For best results, the sensor should be calibrated before calling this function. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `buf: Buffer to store the received data in (the values will be stored in the following order: red, green, blue)`
`void ecrobot_term_color_sensor(U8 port_id)` | Terminates I2C communication used for the Color Sensor. This function should be implemented in the device terminate hook routine. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`


![HiTechnic compass sensor](http://lejos-osek.sourceforge.net/ecrobot_c_api_files/HiTechnicSensor.jpg)

If you came from nxtOSEK: Probably you will miss the function `void ecrobot_cal_compass_sensor(U8 port_id)`. In our opinion calibrating that way doesn't work because calibrating this sensor is a multistate process: starting calibration, spin the sensor, end the calibration.  

HiTechnic compass sensor | Description
--- | ---
`void ecrobot_init_compass_sensor(U8 port_id)` | Initializes a port for I2C communication for Compass Sensor. This function should be implemented in the device initialize hook routine. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`S16 ecrobot_get_compass_sensor(U8 port_id)` | Read the current direction meassured by the HiTechnic compass sensor at the specified port. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> The current direction in degrees meassured by the sensor, ranging from 0 to 360
`void ecrobot_term_compass_sensor(U8 port_id)` | Terminates I2C communication used for Compass Sensor. This function should be implemented in the device terminate hook routine. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`void ecrobot_cal_start_compass_sensor(U8 port_id)` | Start the HiTechnic compass sensor calibration. You should calibrate a compass sensor when it is mounted on your robot in the way you want to use it. So the sensor will be calibrated for your specific environment/robot. The calibration adjustment is stored persitent on the sensor itself even if it is turned off. For more information see the HiTechnic documentation. Calibrating the compass sensor takes 3 steps. (1) Call this function. (2) Move the sensor/robot in a circle (540 degrees - 720 degrees  within 20 seconds). (3) Call the appropriate end_calibration function. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`
`U8 ecrobot_cal_end_compass_sensor(U8 port_id)` | Finish the HiTechnic compass sensor calibration. Read the information in the appropriate start_calibration function first. This function is the third step and finishs the calibration process. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> <br> Returns: <br> 1 if the calibration was successful, 0 otherwise


# Buttons

[[https://github.com/ev3osek/ev3osek/blob/master/wiki/ecrobotcapi/buttons.jpg|alt=octocat|width=400px]]

Buttons | Description
--- | ---
`U8 ecrobot_is_ENTER_button_pressed(void)` | Returns status of the enter button. <br> <br> Returns: <br> 1(is pressed), 0(is not pressed)
`U8 ecrobot_is_RUN_button_pressed(void)` | Returns status of the run button. <br> <br> Returns: <br> 1(is pressed), 0(is not pressed)


# I²C


<img src="https://upload.wikimedia.org/wikipedia/commons/9/95/I2c_logo.svg" alt="I2C" width="94" />

I²C | Description
--- | ---
`void ecrobot_init_i2c(U8 port_id, U8 type)` | Init a NXT sensor port for I2C communication. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `type: LOWSPEED_9V, LOWSPEED`
`U8 ecrobot_wait_i2c_ready(U8 port_id, U32 wait)` | Wait until I2C communication is ready. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `wait: wait time out in msec` <br> <br> Returns: <br> 1(I2C is ready), 0(time out)
`SINT ecrobot_send_i2c(U8 port_id, U32 address, SINT i2c_reg, U8 *buf, U32 len)` | Send I2C data. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `address: 0x01 to 0x7F (Note that addresses are from 0x01 to 0x7F not even numbers from 0x02 to 0xFE as given in some I2C device specifications. They are 7-bit addresses not 8-bit addresses)` <br> `i2c_reg: I2C register e.g. 0x42` <br> `buf: buffer containing data to send` <br> `len: length of the data to send` <br> <br> Returns: <br> 1(success), 0(failure)
`SINT ecrobot_read_i2c(U8 port_id, U32 address, SINT i2c_reg, U8 *buf, U32 len)` | Read I2C data. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D` <br> `address: 0x01 to 0x7F (Note that addresses are from 0x01 to 0x7F not even numbers from 0x02 to 0xFE as given in some I2C device specifications. They are 7-bit addresses not 8-bit addresses)` <br> `i2c_reg: I2C register e.g. 0x42` <br> `buf: buffer to return data` <br> `len: length of the return data` <br> <br> Returns: <br> 1(success), 0(failure)
`void ecrobot_term_i2c(U8 port_id)` | Terminate a NXT sensor port used for I2C communication. <br> <br> Parameters: <br> `port_id: EV3_PORT_A, EV3_PORT_B, EV3_PORT_C, EV3_PORT_D`


# Internal status

Internal status | Description
--- | ---
`U16 ecrobot_get_battery_voltage(void)` | Get the voltage of the battery. <br> <br> Returns: <br> The volatge of the battery.
`U16 ecrobot_get_battery_current(void)` | Get the current of the battery. <br> <br> Returns: <br> The current of the battery.
`U32 ecrobot_get_systick_ms(void)` | Get the current tick in milliseconds. <br> <br> Returns: <br> The current tick in milliseconds.
`void ecrobot_wait_ms(U32 ms)` | Wait for the specified amount of time. Waiting with this function is an active waiting which will block until the time has elapsed. <br> <br> Parameters: <br> `ms: The time to wait in milliseconds` 