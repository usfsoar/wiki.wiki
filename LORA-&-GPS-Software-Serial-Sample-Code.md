## LORA Transceiver, GPS and Software Serial

A maybe common approach to creating a GPS transceiver would be to connect both a LoRa module and a GPS module to the same microcontroller and constantly have the GPS and Lora alternate the times they're listening (using the software serial):
```mermaid
flowchart LR
gps -- Listen at every <br> EVEN loop count --- m{{microcontroller}}
lora -- Listen at every <br> ODD loop count --- m

```

**However** GPS has quirk, when it's receiving it's coordinates no other function can be performed otherwise there will be holes in the data. Therefore to get both GPS and Lora working the suggested workflow is at follows:
1. Have LoRa constantly listening for commands from a ground station
2. If the command `gps` is received then turn on a boolean to focus only on GPS reading
3. Have a conditional at the beginning of the loop to only perform GPS reading 
4. Constantly store the GPS data in a global string
5. Once a full message has been received release the booelan from focusing on GPS
6. Relay back the information to the LoRa from the global GPS string

Here is some code for reference: (mySerial is the GPS software serial)
```c++
void loop() {
  if(!gps_focus){
    lora.listen();  
    String incomingString ="";
    if(lora.available()){
      Serial.print("Request Received: ");
      incomingString = lora.readString();
      delay(50);
      char dataArray[incomingString.length()];
      incomingString.toCharArray(dataArray, incomingString.length());
      char* data = strtok(dataArray,",");
      data = strtok(NULL,",");
      data = strtok(NULL, ",");
      Serial.println(data);
      gps_focus = true;
      gps_focus_cycles = 0;
    }
  }
  if(gps_focus){
    mySerial.listen();
    char c = GPS.read();
    if ((c) && (GPSECHO)){
      Serial.write(c);
    }

    if (GPS.newNMEAreceived()) {
      if (!GPS.parse(GPS.lastNMEA())){
        gps_focus_cycles++;
        Serial.println("Failed to parse");
        return;
      }
      char* gps_data = GPS.lastNMEA();
      Serial.println(gps_data);
      String gps_data_string = String(gps_data);
      lora.listen();
      send_command(gps_data_string);

      Serial.println();
      Serial.print("Releasing GPS Focus. Took cycles: ");
      Serial.println(gps_focus_cycles);
      gps_focus = false;
      gps_focus_cycles = 0;
    }
    else if (gps_focus_cycles > GPS_FOCUS_MAX){
      gps_focus = false;
      gps_focus_cycles = 0;
      Serial.println("GPS Focus Timed Out");
    }
    else{
      gps_focus_cycles++;
    }
  }
}
```