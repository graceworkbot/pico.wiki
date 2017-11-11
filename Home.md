Colour Music Sensor
  
Things you will need:  
* Arduinio Nano V3 Board  
* 8 Ohms 0.3W Speaker  
* Colour Sensor TCS3200  
* Superflux RGB LED  
* Micro SD Card Adapter  
* Micro SD Card 
* Micro SD Card Reader    
* NPN Transistor  
* Wires   
* Soldering Iron  
* Solder
  
For the physical board connections, we will be following this arduino nano pinout:
![](http://lab.dejaworks.com/wp-content/uploads/2016/08/Arduino-Nano-Pinout-1024x724.png)  
Note: We will be following the numbers in purple, so pin 1 will be TX1 on the board, pin 5 will be D5 and so on.

Step 1: Connect the Color Sensor to the Arduino Nano board. The pins will be as follows: GND > GND, S1 > A2, S0 > A0, S3 > D7, S2 > A3, OUT > D8, VCC > 5V.

Step 2: Speaker + > 5V, Speaker - > Collector leg of the NPN Transistor.

Step 3: Base leg of the NPN Transistor > D9 on the arduino board.

Step 4: Emitter leg of the NPN Transistor > GND on the arduino board.

![](http://www.talkingelectronics.com/projects/TheTransistorAmplifier/images/Fig2.gif)

Step 5: Connect the Superflux RGB LED to the Arduino Nano Board. The pins are as follows: Red > D6, Green > D3, Blue > D5, Anode > GND.

![](https://www.pcboard.ca/image/cache/catalog/products/leds/piranha_led_blank.jpg/piranha_rgb_specifications-500x500_0.jpg)

Step 6: Connect the MicroSD Card Adpater to the Arduino Nano Board. The pins are as follows: CS > D4, SCK > D13, MOSI > D11, MISO > D12, VCC > 3V3, GND > GND.

Step 7: Download Arduino Genuino IDE [here](https://www.arduino.cc/en/Main/Software) 

Step 8: Download sound files [here](https://drive.google.com/drive/folders/1mxYwxa_QX9jZvNwGQW3wbFJjMyp0T4TA?usp=sharing) and extract them to the SD card. **Do not** copy the whole folder directly, extract them from the folder.
 
Note: You have to download the TMRpcm library to get it to work. You can download it from [here](https://github.com/TMRh20/TMRpcm). You can read more about how the TMRpcm code works from [here](https://github.com/TMRh20/TMRpcm/wiki).

Source Code for the color Music Sensor:

```
#include <SPI.h>
#include <SD.h>
#include <TMRpcm.h>
#define SD_ChipSelectPin 10

File root;
TMRpcm tmrpcm;

#define S0 14
#define S1 16
#define S2 17
#define S3 7
#define sensorOut 8

//int redPin = 9;
int redPin = 6;
int greenPin = 3;
int bluePin = 5;

int frequency_red = 0;
int frequency_grn = 0;
int frequency_ble = 0;

void setup() {
  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(S3, OUTPUT);
  pinMode(sensorOut, INPUT);
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
  // Setting frequency-scaling to 20%
  digitalWrite(S0, HIGH);
  digitalWrite(S1, LOW);
  tmrpcm.speakerPin = 9;
  //tmrpcm.setVolume(7);
  
  Serial.begin(9600);
  
  while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }

  Serial.print("Initializing SD card...");

  if (!SD.begin(4)) {
    Serial.println("initialization failed!");
    return;
  }
  Serial.println("initialization done.");

  root = SD.open("/");

  printDirectory(root, 0);

  Serial.println("done!");
  
}

void printDirectory(File dir, int numTabs) {
  while (true) {
    File entry =  dir.openNextFile();
    if (! entry) {
      // no more files
      break;
    }
    for (uint8_t i = 0; i < numTabs; i++) {
      Serial.print('\t');
    }
    Serial.print(entry.name());
    if (entry.isDirectory()) {
      Serial.println("/");
      printDirectory(entry, numTabs + 1);
    } else {
      // files have sizes, directories do not
      Serial.print("\t\t");
      Serial.println(entry.size(), DEC);
    }
    entry.close();
  }
}

void loop() {
  // Setting red filtered photodiodes to be read
  digitalWrite(S2, LOW);
  digitalWrite(S3, LOW);
  // Reading the output frequency
  frequency_red = pulseIn(sensorOut, LOW);
  // Printing the value on the serial monitor
  Serial.print("R= ");//printing name
  Serial.print(frequency_red);//printing RED color frequency
  Serial.print("  ");
  delay(100);

  // Setting Green filtered photodiodes to be read
  digitalWrite(S2, HIGH);
  digitalWrite(S3, HIGH);
  // Reading the output frequency
  frequency_grn = pulseIn(sensorOut, LOW);
  // Printing the value on the serial monitor
  Serial.print("G= ");//printing name
  Serial.print(frequency_grn);//printing RED color frequency
  Serial.print("  ");
  delay(100);
// Setting Blue filtered photodiodes to be read
  digitalWrite(S2, LOW);
  digitalWrite(S3, HIGH);
  // Reading the output frequency
  frequency_ble = pulseIn(sensorOut, LOW);
  // Printing the value on the serial monitor
  Serial.print("B= ");//printing name
  Serial.print(frequency_ble);//printing RED color frequency
  Serial.println("  ");
  delay(100);
  
  if ((frequency_red > 104 && frequency_red < 120) && (frequency_grn > 182 && frequency_grn < 212) && (frequency_ble > 128 && frequency_ble < 145))
  {
    Serial.println("red");
    setColor(255, 0, 0); // Red
    tmrpcm.play("1.wav"); 
  }
    if ((frequency_red > 80 && frequency_red < 98) && (frequency_grn > 165 && frequency_grn < 189) && (frequency_ble > 119 && frequency_ble < 138))
  {
    Serial.println("red orange");
    setColor(255, 69, 0); // Red Orange 
    tmrpcm.play("2.wav"); 
  }
    if ((frequency_red > 80 && frequency_red <  89) && (frequency_grn > 128 && frequency_grn < 143) && (frequency_ble > 106 && frequency_ble < 129))
  {
    Serial.println("orange");
    setColor(255, 140, 0); // Orange
    tmrpcm.play("3.wav"); 
  }
    if ((frequency_red > 69 && frequency_red < 80) && (frequency_grn > 93 && frequency_grn < 103) && (frequency_ble > 102 && frequency_ble < 127))
  {
    Serial.println("yellow orange");
    setColor(255, 215, 0); // Yellow Orange
    tmrpcm.play("4.wav"); 
  }
    if ((frequency_red > 68 && frequency_red < 77) && (frequency_grn > 84 && frequency_grn < 92) && (frequency_ble > 97 && frequency_ble < 106))
  {
    Serial.println("yellow");
    setColor(190, 255, 0); // Yellow
    tmrpcm.play("5.wav"); 
  }
      if ((frequency_red > 130 && frequency_red < 153) && (frequency_grn > 117 && frequency_grn < 135) && (frequency_ble > 110 && frequency_ble < 127))
  {
    Serial.println("yellow green");
    setColor(0, 255, 10); // Yellow Green
    tmrpcm.play("6.wav"); 
  }
  if ((frequency_red > 161 && frequency_red < 183) && (frequency_grn > 143 && frequency_grn < 163) && (frequency_ble > 45 && frequency_ble < 54))
  {
    Serial.println("green");
    setColor(125, 230, 0); // Green
    tmrpcm.play("7.wav"); 
  }
        if ((frequency_red > 150 && frequency_red < 163) && (frequency_grn > 120 && frequency_grn < 126) && (frequency_ble > 65 && frequency_ble < 76))
  {
    Serial.println("blue green");
    setColor(0, 255, 255); // Green Blue
    tmrpcm.play("8.wav"); 
  }
  if ((frequency_red > 181 && frequency_red < 199) && (frequency_grn > 172 && frequency_grn < 190) && (frequency_ble > 92 && frequency_ble < 106))
  {
    Serial.println("blue");
    setColor(0, 0, 255); // Blue
    tmrpcm.play("9.wav");
  }
    if ((frequency_red > 160 && frequency_red < 176) && (frequency_grn > 188 && frequency_grn < 211) && (frequency_ble > 104 && frequency_ble < 119))
  {
    Serial.println("blue violet");
    setColor(133, 21, 255); // Blue Violet
    tmrpcm.play("10.wav");
  }
    if ((frequency_red > 126 && frequency_red < 138) && (frequency_grn > 184 && frequency_grn < 196) && (frequency_ble > 102 && frequency_ble < 112))
  {
    Serial.println("violet");
    setColor(150, 50, 180); // Violet
    tmrpcm.play("11.wav");
  }
    if ((frequency_red > 102 && frequency_red < 111) && (frequency_grn > 185 && frequency_grn < 199) && (frequency_ble > 110 && frequency_ble < 123))
  {
    Serial.println("red violet");
    setColor(255, 21, 133); // Red Violet
    tmrpcm.play("12.wav");
  }

}

void setColor(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin, redValue);
  analogWrite(greenPin, greenValue);
  analogWrite(bluePin, blueValue);
}
int redPin = 12;
int greenPin = 11;
int bluePin = 10;
void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
}
void loop() {
  
  setColor(255, 0, 0); // Red 
  delay(1000);
  setColor(255, 69, 0); // Red Orange
  delay(1000);
  setColor(255, 140, 0); // Orange
  delay(1000);
  setColor(255, 215, 0); // Yellow Orange
  delay(1000);
  setColor(190, 255, 0); // Yellow
  delay(1000);
  setColor(0, 255, 10); // Yellow Green
  delay(1000);
  setColor(125, 230, 0); // Green
  delay(1000);
  setColor(0, 255, 255); // Green Blue
  delay(1000);
  setColor(0, 0, 255); // Blue
  delay(1000);
  setColor(133, 21, 255); // Blue Violet
  delay(1000);
  setColor(150, 50, 180); // Violet
  delay(1000);
  setColor(255, 21, 133); // Red Violet
  delay(1000);

}
void setColor(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin, redValue);
  analogWrite(greenPin, greenValue);
  analogWrite(bluePin, blueValue);
}
```
