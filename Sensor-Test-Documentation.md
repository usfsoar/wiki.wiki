# Altimeter Trigger test:
## 23-24 Documentation:
### Objectives:
- [ ]  To test the logic for the microcontroller's response to the Altimeter Module during changes in height
- [ ]  To test deployment logic and stepper motor functionality

### Methodology:
* We hooked up the BMP390 module to the ESP32S3 on a breadboard, using the same pins the final version will use.
![image](https://github.com/user-attachments/assets/2c512706-d09f-481a-80cc-58d6f8317985)
* We go to the [laurel parking garage](https://maps.app.goo.gl/kje8jKBgJGmYyfL68), go to the top floor then descend to get altimeter data, and test triggering procedure
* Testing triggering procedure: take the altimeter data on the top floor and walk down the stairs to simulate the rocket reaching apogee and descending. The code should trigger right after apogee.

### Results: 
The following altimeter values were recorded on each floor of the parking garage:
|Floor|Height|
|-----|------|
5th | 0.3
4th | -2.8
3rd | -6.5
2nd | -9.8
1st | -13.7

> Based on these values we executed our testing making 0 as a threshold (so that it would only activate past the 5th floor).