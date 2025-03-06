Welcome to the BAE305-SP25-Lab5 wiki!
# Lab 5: Microcontrollers
* By: Philip Caldbeck and McKenzie Pickard

# Summary

The main goal of this lab was to become familiar with microcontrollers by using an Arduino to control an LED. We explored fundamental concepts such as digital and analog signals, Pulse Width Modulation (PWM), and the functionality of input components like potentiometers and photoresistors.

Throughout the lab, we programmed an LED to blink, adjusted its brightness with a potentiometer, controlled it using a photoresistor, and implemented PWM for smooth dimming. These exercises provided hands-on experience with programming microcontrollers in the Arduino IDE, working with sensors, and understanding signal modulation. Successfully completing these tasks demonstrated how microcontrollers process inputs and manage outputs efficiently.

## Material
* 330 Ω resistor
* SparkFun Inventor's Kit:
   * RedBoard
   * Photoresistor
   * LED
   * 10 kΩ Potentiometer
   * Momentary Button
   * 10 kΩ Resistor

# Assembly Procedure

### Part 1 – Blinking an LED

Figure 1

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab5/blob/main/IMG_3601.jpg?raw=true" width="350" height="500">

* Download the Arduino IDE software to program, compile, and upload your code ([Arduino Software](https://www.arduino.cc/en/software)).
* If you haven’t already, assemble your RedBoard and breadboard onto the SparkFun Base. Then, connect the RedBoard to the computer and start the Arduino IDE.
* Select the Arduino UNO board (Tools > Board > Arduino Uno) and the correct COM port (Tools > Port > COM?). Open the Blink program (File > Examples > Basics > Blink) and upload it to the Arduino (Code 1).
* (Figure 1) Connect a 330 Ω resistor in series with an LED, then connect the circuit to pin 13 on the RedBoard. Attach a wire from the RedBoard to the 330 Ω resistor for 5V and connect the GRN pin to the end of the circuit.

### Part 2 – Controlling an LED with a Potentiometer
* Open the sample program Analog Read Serial (Examples > Basics > AnalogReadSerial) and run it on the Arduino.
* Using the previous circuit, connect the potentiometer to the board with a 5V wire and a Ground wire attached to either end. Connect the middle pin to pin A0 (Figure 2). Demonstrate that the program is running properly using the Serial Monitor (Tools > Serial Monitor). Before continuing, verify that the Baud Rate on the Serial Monitor is set to 9600bps.
* Modify the code so that it controls the LED and sets the blinking time based on the value read from the potentiometer (code 2).

### Part 3 – Controlling an LED with a Photoresistor

Figure 3

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab5/blob/main/IMG_3586.jpg?raw=true" width="350" height="500">

* (Figure 3) Remove the potentiometer and replace it with a photoresistor in series with a 10 kΩ resistor. Connect the A0 pin between the photoresistor and the resistor. The 5V pin should be connected to the photoresistor, and the GRN pin should be connected to the end of the 10 kΩ resistor. The analog input should be connected to the node between the photoresistor and the resistor.
* Use the same program from Part 2 as a guideline.
* Use different objects to cover or partially block light from the photoresistor to observe changes in sensor readings.
* Implement an if-else statement to turn on the LED only when the brightness sensed by the photoresistor is low. This mimics a nightlight—turning on in the dark and turning off in bright conditions (code 3).

### Part 4 – LED Dimmer Using PWM

Figure 4

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab5/blob/main/IMG_3587.jpg?raw=true" width="350" height="500">

* Using the same circuit from Figure 2, change the LED pin to one that is PWM-capable. A PWM-capable pin is in the digital section and has a “~” symbol next to the number (Figure 4).
* Read the voltage from the potentiometer and map the voltage value from 0 to 1023 to a range of 0 to 255 using the function map(value, fromLow, fromHigh, toLow, toHigh). Write the mapped value to the LED pin using the function analogWrite(pin, mappedvalue) (Code 4).
* For the discussion question in Part 4, connect the oscilloscope to the LED pin. Observe and record how the signal and LED brightness change when adjusting the potentiometer. Be sure to take a photo of the oscilloscope signal for your report.

## Test Equipment
* Oscilloscope
* Computer Running Arduino IDE

## Test Procedures

* Before building the circuits, remember that the long end of the LED is positive and the short end is the negative end. 
* If using the SparkFun Kit, make sure to screw in the RedBoard to the SparkFun Board. 
### Part 1
* To decrease the delay until the LED stops blinking, look at the delay (); function under the void loop.
### Part 2
* For the code, you will be adding in multiple lines for the potentiometer into the void loop function. 
### Part 3
* To measure the range of the analog values, you can use your hand to completely cover the sensor or use the flashlight function on a phone to find the maximum value.
* The If else statement for the code syntaxis: 
````
if(logic statement){
//run if true
}
else{
//run if false
}
````

# Results

Table 1: Measured values
| Resistor Type | Assumed Value | Measured Value|
|:--:|:--:|:--:|
|LED | 350 | 348.6 |
| Orange, Orange, Brown, Gold | 330 | 328.2 |


Code 1
````
/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://www.arduino.cc/en/Main/Products

  modified 8 May 2014
  by Scott Fitzgerald
  modified 2 Sep 2016
  by Arturo Guadalupi
  modified 8 Sep 2016
  by Colby Newman

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink
*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(14);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(14);                      // wait for a second
}
````

Code 2
````
/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);


  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability


  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(analogRead(A0));                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(analogRead(A0));                      // wait for a second
}
````

Code 3
````
/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);


  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability

if(sensorValue<600) {
  digitalWrite(LED_BUILTIN, HIGH);
  }
  //run if true
  
else{
  digitalWrite(LED_BUILTIN, LOW);
  //run if false
}
 
}
````

Code 4
````
/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);


  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability


  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(analogRead(A0));                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(analogRead(A0));                      // wait for a second
  int mappedValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(2,mappedValue);
}
````

# Discussion

## Part 1-Blinking an LED

### **4. What does this program do? What are the major sections of the computer program and what does each section do?**

This program turns an LED on and off repeatedly, making it blink at a specified delay that the user can adjust by changing the delay value manually.

The major sections of this code are comprised of the following:

**Comment Block:** This section introduces the user to the purpose of the code, provides the credits for the contributors and authors of the code, 
        and a reference link to the original tutorial.

**Setup Function (void setup()):** This section of code runs once when the Arduino board has been powered on or an updated code is downloaded and the board resets. Inside this part the code contains: ````pinMode(LED_BUILTIN, OUTPUT);```` This configures the LED as an output, which allows it to be controlled.

**Loop Function (void loop()):** This function runs continously, hence the name "loop". Within the loop, the following steps run:

Turn ON the LED: ```` digitalWrite(LED_BUILTIN, HIGH); ```` This sends a "high" signal to the LED, which turns it on.

Wait for 14 milliseconds:```` delay(14) ````

Turns OFF the LED:````digitalWrite(LED_BUILTIN, LOW);````This sends a "low" signal to the LED, turning it off.

The program then delays for another 14 milliseconds before repeating the loop.


### What is the value of your delay now? What field may this “persistence of vision” play a greater role in? Discuss this further in your lab report.
* (a) Our "eyecrometers" determined the delay for this phenomena to be approximately 14 milliseconds.

* (b) This "persistence of vision" plays an important role in animation, LED screens, televisions, and even simple devices like automotive lighting. Anything that requires light or information to be displayed in a continous (or at least continous to the human eye) would use this system.

* (c) Even though the LED turns off and on repeatedly, it appears to be continuously on. This demonstrates how human perception is limited by our temporal resolution (or essentially frames per second) at which we can perceive the world. A 14-millisecond delay is enough to make the LED appear continuously "ON" because our brain can not process the change in this information fast enough. This is incredibly important for making seamless transitions, especially in film making, visual media, and effective lighting and display systems.

## Part 2-Controlling an LED with a potentiometer

Discussion Questions:

**a. What is the difference between an analog and a digital signal?**
Analog and digital signals differ in how they can collect, interpret, and send data or information. An analog signal is a continuous signal that can take on any value within a range. A digital signal, however, is represented by discrete values. Digital is most commonly seen in the binary form of "0s" and "1s", which essentially act as a yes/no or on/off store of information. For this reason, analog signals are smoother and vary over time, while digital signals are abrupt. However, this abruptness makes the digital signal more resistant to noise in the data/information and more reliable for computers to use in processing.

**b. In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?**

An analog signal is very effective at representing information such as temperature changes, sound waves, and values of light intensity. This is because the continuous and smooth nature of analog signals aligns well with the continuous and smooth nature of these natural phenomena. In fact, a lot of the phenomena in the real world can be best represented through the use of analog signals. On the other hand, digital signals convey information through only two states. These states, HIGH (in binary 1s) and LOW (in binary 0s), create an absolute or discrete way of interpreting information where the signal is either fully on or fully off. This works well in computers and digital clocks, where the system is steady and predictable, and there are no random or variable conditions (such as when measuring temperature, particle/contaminant flow in fluid mechanics, and animal migration phenomena).

**c. What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?**

The analog input from the potentiometer ranges from 0-1023. This value is directly related to the delay. When the value of this input is high, the delay increases, which causes the Serial Monitor to refresh more slowly. We can see this visually in the window as the values are printed slower and slower the higher the input is. Conversely, when the input from the potentiometer is low, the delay is reduced, which causes the Serial Monitor to refresh and read values much faster.

## Part 3 – Controlling an LED with a photoresistor
**Try different objects to block the light on the photoresistor. What are the minimum and maximum analog values you can detect with this circuit?**

By using various objects, we were able to achieve a range of 224 (by covering it completely with our hands) to 1023 (by beaming our phone flashlight directly on it), as seen on the serial monitor.

**Does the LED turn on immediately after blocking the light? When you remove the object blocking the light, does the LED turn off immediately? Why?**

No, the response by the system is not immediate but is very close to immediate. There is a negligible delay between blocking the light and the LED turning on & allowing the light to pass and the LED turning off. While we can still see this delay with the naked eye, most of the delay depends on how quickly we can cover the sensor or allow light to pass. Also, there are limitations to our sensor and the Arduino Uno processing system speed itself. The LED, of course, does not have an immediate response, but the delay is very small.

## Part 4 – LED dimmer using PWM

3. Discussion Question:
Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer

When the serial monitor shows an increasing value of the potentiometer, the oscilloscope begins to approximate and eventually reach 5V. See Figure 5:

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab5/blob/main/IMG_2783.jpg" width="350" height="500">

Conversely, when the serial monitor shows a decreasing value of the potentiometer, the oscilloscope begins to approximate and eventually reach 0V. See Figure 6:

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab5/blob/main/IMG_2786.jpg" width="350" height="500">

# Conclusion
In this lab, the primary object involved exploring the uses of microcontrollers in controlling devices such as LEDs. We gained experience in the basics of analog and digital signals, the uses of pulse-width modulation (PWM) as method of approximation of analog signals, and learned how to use physical input devices such as potentiometers and photoresistors. Between blinking the LED, gain control of its brightness, implementing a light-dependent "on/off switch" through the photoresistor and programming logic, this lab covered several important concepts and well equipped us for the work we will do on our projects this semester. The ability to control the output of a device based upon certain input criteria is crucial in all systems, and this lab provided a diverse set of tasks to demonstrate the capabilities and limitations of these devices.

Some of the key tasks involved programming the LED outputs, using the potentiometer to vary the LED brightness, and using PWM to smooth out transitions when using digital circuitry. We created a functioning "nightlight" and visually observed the limitations in processing speed and on/off delay of the system. Additionally, the use of an oscilloscope to gain a deeper understanding of the wave or signal pattern demonstrated the ability of microcontrollers to process analog signals. A key takeaway from this lab is the uses of signal modulation and how the delay in responsiveness could play a role in the correct functionality of a system. For example, our project this semester is a pinball machine in which we plan to use IR sensors to detect the pinball passing through a scoring hole. Understanding the delay and limitations of these IR sensors will help us determine the optimal way to control the pinball's speed and trajectory as it passes across the sensing window. This lab provided excellent practical experience that is critical in the fields of visual media, robotics, automation, and signal processing.