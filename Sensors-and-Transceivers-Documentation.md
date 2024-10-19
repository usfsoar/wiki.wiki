Component Name: Adafruit BNO055

Main Connection Type: I2C

Data that is Outputted:
* Absolute Orientation (Euler Vector, 100Hz) - Three-axis orientation data based on a 360° sphere 
* Absolute Orientation (Quaternion, 100Hz) Four-point quaternion output for more accurate data manipulation 
* Angular Velocity Vector (100Hz) Three axes of 'rotation speed' in rad/s 
* Acceleration Vector (100Hz) Three axis of acceleration (gravity + linear motion) in m/s^2 
* Magnetic Field Strength Vector (20Hz) Three axis of magnetic field sensing in micro Tesla (uT) 
* Linear Acceleration Vector (100Hz) Three axes of linear acceleration data (acceleration minus gravity) in m/s^2 ©Adafruit Industries
* Gravity Vector (100Hz) Three axes of gravitational acceleration (minus any movement) in m/s^2 
* Temperature (1Hz) Ambient temperature in degrees Celsius

Power Requirements:

VIN: 3.3V-5V

3Vo: 3.3V (up to 50 mA)

Links For more information: https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/overview 

Links For Code and Library Documentation: https://github.com/adafruit/Adafruit_BNO055/tree/master 

Link For IMU Code From SOAR Classes Files (CPP): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/soar_imu.cpp

Link For IMU Code From SOAR Classes Files (h): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/soar_imu.h 

Vendors (average price ~$35): 

[Adafruit](https://www.adafruit.com/product/2472) - $34.95

[Electromaker](https://www.electromaker.io/shop/product/adafruit-9-dof-absolute-orientation-imu-fusion-breakout-bno055?gad_source=1&gclid=Cj0KCQjwgrO4BhC2ARIsAKQ7zUnbvZiZzW4Qu4MIDoywCEmJP0gZZOD4BgpeNf1i89V6LWterwqbFN4aAqV9EALw_wcB) - $34.95
_________________________________________________________________________________________________________________________________________________________
Component Name: Adafruit BMP390

Main Connection Type: I2C and SPI (Two versions of the same component)

Data that is Outputted: 
* Temperature (Celsius) 
* Pressure (Hectopascals)
* Altitude (Meters)

Power Requirements: 

Vin: 3V-5V

3Vo: 3.3V (up to 100 mA) 

Links for more information: https://learn.adafruit.com/adafruit-bmp388-bmp390-bmp3xx/overview

Links For Code and library Documentation: https://adafruit.github.io/Adafruit_BMP3XX/html/index.html

Link For Barometer Code From Classes Files (CPP): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/soar_barometer.cpp 

Link For Barometer Code From Classes Files (h): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/soar_barometer.h 

Vendors (average price ~$12): 

[Amazon](https://www.amazon.com/Precision-Barometric-Pressure-Altimeter-Arduino/dp/B08SQ7RCSV/ref=asc_df_B08SQ7RCSV/?tag=hyprod-20&linkCode=df0&hvadid=693507718463&hvpos=&hvnetw=g&hvrand=14927004560401347581&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9197978&hvtargid=pla-1395869138835&psc=1&mcid=92896af62b473fe6930ef22133d6d7b4) - $14.90

[Adafruit](https://www.adafruit.com/product/4816?gad_source=1&gclid=Cj0KCQjwgrO4BhC2ARIsAKQ7zUnff94Hn0Jc3cAVdrmlFVmfLjfKSHPT-JITaqOTrw-bECR4HKYGoUwaAmeQEALw_wcB) - $10.95
_________________________________________________________________________________________________________________________________________________________
Component Name: Adafruit Ultimate GPS Featherwing

Main Connection Type: UART

Data that is Outputted (format is in NMEA Sentences): 
* Time
* Date
* Latitude
* Longitude
* Altitude
* Estimated Land Speed
* Fix Type

Power Requirements:

Vin: 3V-5.5V, 20 mA (25 mA for tracking)

Links for more information: https://learn.adafruit.com/adafruit-ultimate-gps-featherwing/overview

Links For Code and Library Documentation: https://docs.circuitpython.org/projects/gps/en/latest/api.html | https://github.com/adafruit/Adafruit_GPS

Links For SOAR GPS Code from Class Repository (CPP): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_gps.cpp

Links For SOAR GPS Code from Class Repository (h): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_gps.h 

Vendors (average price ~$24.50): 

[Adafruit](https://www.adafruit.com/product/3133) - $24.95

[Amazon](https://www.amazon.com/Adafruit-3133-Ultimate-GPS-FeatherWing/dp/B01G00Q5HA/ref=asc_df_B01G00Q5HA/?tag=hyprod-20&linkCode=df0&hvadid=693620629591&hvpos=&hvnetw=g&hvrand=15906098869776842611&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9197978&hvtargid=pla-783107680000&psc=1&mcid=60dbc78b567e3dbfbdc502835a48f896) - $24.21
_________________________________________________________________________________________________________________________________________________________
Component Name: Adafruit Ultimate GPS Flora

Main Connection Type: UART

Data that is Outputted (format is in NMEA Sentences):
* Time
* Date
* Latitude
* Longitude
* Altitude
* Estimated Land Speed
* Fix Type

Power Requirements: 3.3V, 20 mA

Links for more information: https://learn.adafruit.com/flora-wearable-gps/overview

Links For Code and Library Documentation: https://docs.circuitpython.org/projects/gps/en/latest/api.html | https://github.com/adafruit/Adafruit_GPS

Links For SOAR GPS Code from Class Repository (CPP): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_gps.cpp

Links For SOAR GPS Code from Class Repository (h): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_gps.h 

Vendors: 

[Jameco](https://www.jameco.com/z/1059-Adafruit-Industries-Flora-Wearable-Ultimate-Gps-Module_2503887.html?srsltid=AfmBOoqgokX4-Ejd5rkKqZqo01Bs-0dbSieuPgPhb4LtD2Q8sCddwOnO) - $28.15

[Adafruit](https://www.adafruit.com/product/1059) - $24.95
_________________________________________________________________________________________________________________________________________________________
Component Name: Reyax LoRa RYLR998

Operating Frequency: 820-960 Mhz

Chip: SemTech SX1276

Main Connection Type: UART

Power Requirement: 2.3V-3.6V (power-saving mode: 0.06-5.5 mA, sleep mode: 10 µA, receive mode: 17.5 mA, Transmit Mode: 140 mA)

Links for further information: https://reyax.com/products/RYLR998

Links For Code and Library Documentation: https://github.com/technolabelectronics/Reyax-RYLR998-LoRa-Module-with-Arduino.

Links For SOAR LORA Code from Class Repository (CPP): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_Lora.cpp

Links For SOAR LORA Code from Class Repository (h): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_Lora.cpp

Vendors (average price ~$12):

[Amazon](https://www.amazon.com/REYAX-RYLR998-Interface-Antenna-Transceiver/dp/B099RM1XMG/ref=asc_df_B099RM1XMG/?tag=hyprod-20&linkCode=df0&hvadid=693369603354&hvpos=&hvnetw=g&hvrand=12976857027527301048&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9197978&hvtargid=pla-1650422690854&psc=1&mcid=48de169924903fca9c1e0a6224f5e343) - $12.60

[Lemos](https://lemosint.com/product/rylr998-m4/) - $11.99
_________________________________________________________________________________________________________________________________________________________
Component Name: Reyax LoRa RYLR498

Operating Frequency: 390-525 Mhz

Chip: SemTech SX1276

Main Connection Type: UART

Power Requirement: 2.3V-3.6V (power-saving mode: 0.06-5.5 mA, sleep mode: 10 µA, receive mode: 17.5 mA, Transmit Mode: 140 mA)

Links for further information: https://reyax.com/products/RYLR498

Links For Code and Library Documentation: https://github.com/technolabelectronics/Reyax-RYLR998-LoRa-Module-with-Arduino.

Links For SOAR LORA Code from Class Repository (CPP): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_Lora.cpp

Links For SOAR LORA Code from Class Repository (h): https://github.com/usfsoar/NSL_24-25_EECS/blob/main/Classes/SOAR_Lora.cpp


Vendors (average price ~$12.60):

[Amazon](https://reyax.com/products/RYLR498) - $12.60

[Digikey](https://www.digikey.com/en/products/detail/reyax/RYLR498/22237835) - $12.60
_________________________________________________________________________________________________________________________________________________________
Component Name: Adafruit RFM9600W

Operating Frequency: 868-915 Mhz OR 433 Mhz (depends which version)

Main Connection Type: SPI

Power Requirement: 3V-5V

Links for further information: https://learn.adafruit.com/adafruit-rfm69hcw-and-rfm96-rfm95-rfm98-lora-packet-padio-breakouts

Links For Code and Library Documentation: https://github.com/epsilonrt/RadioHead | https://docs.arduino.cc/libraries/radiohead/

Vendors (average price ~$21):

[Jameco](https://www.jameco.com/z/3073-Adafruit-Industries-Adafruit-Rfm96W-Lora-Radio-Transceiver-Breakout-433-MHz-Radiofruit_2512055.html?srsltid=AfmBOopdsEKPfU50CfpqDNbeT8JC7nmpuKJM1bJDX54sd6ZzUFM3LJD5) - $22.95

[Adafruit](https://www.adafruit.com/product/3072) - $19.95









