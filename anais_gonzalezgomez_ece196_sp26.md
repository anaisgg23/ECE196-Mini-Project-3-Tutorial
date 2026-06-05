# Mini Project 3: Using Force Sensitive Resistor (FSR) with ESP32
Anais Gonzalez Gomez 

ECE196 Spring 2026

## **Abstract** 
In this tutorial you will learn about force sensitive resistors (FSR) and how they can be used to measure changes in force or the presence of a touch. Specifically this tutorial focuses on using FSRs readings to control the speed of the motors we worked with in mini project #2. By the end you should be able to connect an FSR, read data from the FSR, and use the readings to control the speed of a motor!

<img src="fsr_image_1.png" width="60%">

## **Intro Concept**
Force sensitive resistors are closely related to the concept of voltage dividers since FSRs use a voltage divider to convert the resistance into a readable voltage signal! Since microcontrollers like our ESP32 read voltage instead of resistance, we need to create a simple voltage divider like this to connect it to our ESP32:

![FSR Schematic](fsr_schematic.png)

In a voltage divider circuit voltage is divided into two resistors in series given the formula $V_{out} = V_{in} \cdot \frac{R_1}{R_1 + R_2}$. Here, the FSR sensor acts as one of the resistors and the other is the 10K resistor that we are putting in series with the FSR. 

This makes it so that $V_{out} = V_{in} \cdot \frac{R_{10k}}{R_{10k} + R_{FSR}}$ where $V_{in}$ is the supply voltage from the ESP32 and $V_{out}$ is the voltage data.

This converts the resistance that the FSR reads into a voltage signal that our ESP32 can read which we can then use for many applications, in our case to control the speed of a DC motor.

## **Getting Started**
Let's get started with connecting and using an FSR! 

**NOTE:** In this tutorial I will be using a breadboard to demonstrate the wiring but the same applies for connecting an FSR to a PCB.

### Required Components
* ESP32 Dev board
* Motor motion shield
* 9V battery and connector
* DC motor
* USB-C cable
* Force sensitive resistor
* 10k resistor

### Instructions
**Part 1: Hardware:**
***
To get started connect the ESP32 board, motor motion shield, 9V battery and connector, and DC motor the same way that it was connected for mini project #2.

Now to connecting the FSR! Start off my connecting the separate components of the FSR using a small screwdriver and then connecting wires to the yellow, red, and black pins like so:

![FSR Connected](fsr_connected.png)

Let's take a look at how the FSR pins should be connected:

![FSR Pin Map](fsr_pin_map.png)
Image from: https://wiki.seeedstudio.com/Grove-Round_Force_Sensor_FSR402/

Here we can see that the black wire should connect to ground, the red wire should connect to the voltage source, the white wire is not connected to anything, and the yellow wire is connected to the output.

Before connecting everything together, remember from the schematic above that we need a resistor in series with our FSR in order for it to work.

**Wiring**

Now let's wire everything to a breadboard like so:
* Connect black wire to ESP32 + Motion Shield ground
* Connect red wire to ESP32 + Motion Shield 3.3V
* Connect yellow/green data wire to breadboard
* Connect 10k resistor in series with data wire

![FSR Wiring](fsr_wiring.png)

Now we just need another wire in series to connect the FSR + 10k resistor to our ESP32 + Motion Shield by connecting it to any GPIO pin, in my case I connected to IO10.

![FSR Wiring 2](fsr_wiring2.png)

**Part 2: Software:**
***

**How do we read data from an FSR?**

First we need to define a constant for the FSR corresponding to the GPIO pin the FSR is connected to:
```C++
const unsigned int FSR_PIN{10};

void setup() {
  pinMode(FSR_PIN, INPUT);
```

With that we can then read data from the FSR using **analogRead**:
```C++
int fsr_value = analogRead(FSR_PIN);
```

Now we can use these readings in many different ways. Let's use it to control the speed at which the motor spins where a light touch makes the motor spin slowly and pressing down make the motor spin a maximum of 255.

**Note:** I have determined my thresholds to the minumum being 0 and the maximum being 4000 but you can determine your own thresholds and see the value of the FSR on the **serial monitor**.

``` C++
const unsigned int MTR_HI{?};
const unsigned int MTR_LO{?};
const unsigned int FSR_PIN{10};

void setup() {
  pinMode(LED, OUTPUT);
  pinMode(MTR_HI, OUTPUT);
  pinMode(MTR_LO, OUTPUT);
  pinMode(FSR_PIN, INPUT);

  Serial.begin(9600);
}

int baseline = 0;
int max_value = 4000;

void loop(){
  int fsr_value = analogRead(FSR_PIN);
  Serial.println(fsr_value);
  delay(100);

  if (fsr_value == baseline) {
    analogWrite(MTR_HI, 0);
    analogWrite(MTR_LO, 0);
  }
  else if (fsr_value >= max_value) {
    analogWrite(MTR_HI, 255);
    analogWrite(MTR_LO, 0);
  }
  else {
    int speed = 100 + (fsr_value) * 290 / (max_value);

    if (speed > 255) {
      speed = 255;
    }
    
    analogWrite(MTR_HI, speed);
    analogWrite(MTR_LO, 0);
  }
}
```
**See how it looks here!** https://youtu.be/dZ2J5GXeycE


Yay! We have now used read data from an FSR and used it to control the speed of the motor!

## **Connection to Final Project**
My team and I are personally using an FSR for our final project to detect when a student has poor posture. The ESP32 reads the data and classifies the posture as it compares it to different thresholds and provides 2 levels of response. First a vibration motor sends a vibration to notify the user to fix their posture. If the user continues to have poor posture step motors apply a gentle tension through wires that are connected from our device to wrist mounted bands so that the user's posture is fixed.

![Final Project Photo](fsr_final_project_application.png)

Check out our project here: https://sites.google.com/ucsd.edu/ece196-postureteam/home

## **Additional Resources**
[FSR Hardware Overview and Specifications](https://wiki.seeedstudio.com/Grove-Round_Force_Sensor_FSR402/)

[FSR Data Sheet](https://cdn.sparkfun.com/assets/8/a/1/2/0/2010-10-26-DataSheet-FSR402-Layout2.pdf)

At the beginning of this tutorial I talked about how FSRs use voltage dividers to convert the resistance into a readable voltage signal. The concept of voltage dividers is taught in ECE35 along with other circuits!

## **AI-Use Disclosure**
No AI was used in the creation of this tutorial.