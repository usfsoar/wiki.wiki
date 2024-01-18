Here is some sample code for a LORA hardware serial connection. This is assuming you're using the default UART pins. This was implemented on an [ESP32S3](https://wiki.seeedstudio.com/xiao_esp32s3_pin_multiplexing/#other-hardware-serial) and worked:
```c++
// Need this for the lower level access to set them up.
#include <HardwareSerial.h>

#define RX -1
#define TX -1

//Define two Serial devices mapped to the two internal UARTs
HardwareSerial Lora(0);

void setup()
{
    // For the USB, just use Serial as normal:
    Serial.begin(115200);
    // And configure MySerial1 on pins RX=D9, TX=D10
    Lora.begin(115200, SERIAL_8N1, RX, TX);
    while(!Lora);
    LoraSend("AT+ADDRESS=5", 500);
    LoraSend("AT+BAND=902000000", 500);
    LoraSend("AT+NETWORKID=5", 500);
}
void loop(){
  
}

void LoraSend(const char *toSend, unsigned long milliseconds){
  for(int i =0; i<3; i++){
    String res = sendATcommand(toSend, milliseconds);
    Serial.println(res);
    if (res.indexOf("+ERR")>=0){
      Serial.println("Err response detected. Retrying...");
    }
    else{
      break;
    }
  }
}

String sendATcommand(const char *toSend, unsigned long milliseconds)
{
  String result;
  Serial.print("Sending: ");
  Serial.println(toSend);
  Lora.println(toSend);
  unsigned long startTime = millis();
  Serial.print("Received: ");
  while (millis() - startTime < milliseconds)
  {
    if (Lora.available())
    {
      char c = Lora.read();
      Serial.write(c);
      result += c; // append to the result string
    }
  }
  Serial.println(); // new line after timeout.
  return result;
}
```