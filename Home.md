Welcome to the Arduino_Temperature_Regulator wiki!

Introduction:

The Kombucha Temperature Regulator (KTR) maintains a user’s desired temperature to ferment Kombucha. The system includes three LEDs (red, blue, and green), two power resistors, a glass cup, a piezo speaker, a fan, an Arduino Uno microcontroller, the kombucha_or_bust.ino code, and an apparatus that holds everything together. The Arduino reads a digital temperature sensor and activates different elements in the system to achieve the desired temperature and to inform the user whether or not the content in the container is at the appropriate temperature. A digital interface displays the desired temperature and the current temperature of the content and will change colors to match the LEDs. When the desired temperature is achieved, the green LED will turn on, the speaker will sing out, and the heater will turn off. The Arduino will continue to read the temperature to detect any fluctuations. If the temperature drops too low, the Arduino will turn on the red LED to inform the user that the heater has been turned back on to heat up the content. If the temperature exceeds the set temperature or the user desires a cooler temperature, the Arduino will turn on the fan and the blue LED to tell the user that the content is cooling. Figure 1 below shows the entire KTR system. The connects between the Arduino Uno Microcontroller, power sources, and the elements on the breadboard--like the piezo speaker, LEDs, and potentiometer--can bee seen in Figure 2 below. 


Project Description:

The KTR system involves many different elements which interact with one another to regulate and maintain the temperature of the system. These components added a significant amount of complexity to the project and, in order to complete the project on time, each team member was assigned a specific role: 

Akhil was in charge of soldering the power resistors together to create the heater and help with coding.
Ricky coded the Arduino system and the Processing interface, along with building the project apparatus.
Chris assisted with the speaker code and helped test different containers.
 Lindsey created the speaker code and Fritzing Arduino wiring diagram.
Isabelle assisted with the LED code and kept precise records in the engineering notebook. 

Although each member was assigned a specific task, everyone was responsible for appropriately contributing to the project. In order to keep track of the project’s progress, detailed notes from each meeting were compiled into the engineering notebook, which can be seen in Appendix A. All successes, failures, problems, and solutions were recorded in the engineering notebook. Figure 3 below displays some of the problems and solutions recorded during the meeting of April 26. 


The KTR was designed with user safety as the main priority and as such, the system has several redundant systems in place for safe operation. A User Manual, which can be seen in Appendix B, was created to provide the user with a system overview, a setup/getting started section, and warnings/cautionary items, which included troubleshooting. Initially, an Ovente Instant Electric Immersion Liquid Heater was going to be used to heat the system but it was determined that exposing the wires on this 120 V heater to splice in a relay would be dangerous and potentially deadly. Searching online for 12 V immersible heaters, the RoadPro RPBH-012 12 V Beverage Heater was purchased since it only required 12 V, which could be safely supplied by a variable power supply. Testing the RPBH-012 revealed that though the heater only requires 12 Volts, it requires over 15 Amps to heat up. A car battery can supply the necessary voltage needed to run the heater but the laboratory voltage sources are only capable of supplying 0.5 Amps. Ordering another heater was not an option so it was recommended to solder 5 W 20 Ω power transfer resistors together in series to create a heater. Several configurations of the resistors were tested: 4 in series, 2 in series, and 1 resistor by itself. After testing each configuration, it was determined that the 2 resistors in series provided the most heat as it was the closest to the 0.5 Amp limit while using 15 volts. 

The initial system called for an immersible heater so a large glass container was chosen as the liquid container, but since the heat source changed to an external heater, the large glass container was no longer a viable option. Due to the low voltage of the new heater, a new container had to be chosen that would best transfer the heat from the resistors to the contents of the container. Several new containers were tested: a bowl made from aluminum foil, a plastic bottle wrapped in aluminum foil, and a glass bowl. For the Al foil bowl, water leaked through the layers which caused a short in the system, so it was discarded as a viable option. The plastic bottle wrapped in Al foil was safer but it did not efficiently transfer heat. The stemless wine glass kept the water safely contained and away from the circuit and its thin walls allowed for quick and efficient heat transfer. 

The remaining components of the system were just as important to its functionality and reliability. Although most of these elements are small, they play an important role in ensuring that the system runs smoothly. The system elements and quantity used to build the circuit are listed below in Table 1.

Component Descriptions and Interfacing:

The LED lights in this project are red, blue, and green which represent the three distinct states of the system. The red LED light turns on when the system is in the heating mode, while the blue LED turns on when the system is in the cooling mode. The green LED lights up when the system is idle and has reached the desired temperature. The LEDs are controlled by the Arduino microcontroller which sends voltage through a digital pin that allows the LED lights to turn on. Three 1 kΩ resistors were used in series with the LEDs to limit the current flowing through the LEDs to prevent them from being damaged.  

One piezo speaker was used in this project to add some complexity and fun to the project. The song code for the piezo speaker was adapted from one of the tutorial codes to create a small tune [2]. When the system reaches the desired temperature, a digital signal is sent out to the speaker at different frequencies which creates a melody.

The digital thermometer used in this project is a DS18B20 waterproof digital probe. The DS18B20 has Arduino libraries named OneWire and DallasTemperature that allow for direct conversions of the measurements to either Fahrenheit or Celsius. The methods requestTemperature() and getTempFByIndex(0) are the methods used to index the temperature sensor in the Arduino code. 

A 10k ohm potentiometer was used to control the voltage supply to the heater. Potentiometers act as adjustable voltage dividers by varying its resistance as the pin is turned. The potentiometer in this project was connected to a 5 V, GND, and an analog input pin. The voltage that was read from the potentiometer was divided by three inside the code and this set the temperature as an integer. 

The transistors in this project acted as switches for the active elements. The way that the transistors were wired enabled the system to break the voltage ground side of the heater and fan when that element was inactive. The transistor setup will allow the project to be adapted for larger applications as a high voltage relay can take the place of the active elements. 

A 15 Volt 0.5 Amp fan is used to simulate the cooling state of the system when the set temperature is lower than the digital thermometer reading. The fan can be upgraded to a chilling system that would more rapidly cool the system by implementing a high voltage relay which would be controlled by the low voltage transistor. 

The Arduino has a built in 5 Volt power source which is used to supply power to the LEDs, the Piezo speaker, and transistors in this project. A 15 volt external voltage source is used to run the power resistors and fan. 

An Arduino Uno R3 microcontroller was used to control the low voltage operations of the system by setting pins to HIGH/LOW (On/Off).These pins are connected to every element in the system. Several external libraries were implemented in this project that helped to streamline the code and reduce runtime errors [1] [3] [4] [5]. The full working Arduino code is available in Appendix C. Figure 4 below displays part of the temperature code used for the system. 



Processing 3.3.3 open source software is used to visually monitor the temperature of the system and the set point of the system on a connected screen. Processing has a serial library that allows for a three way handshake between the Arduino, Processing and the Serial port. The interface, created through processing, models what a digital screen would look like in a commercial setting. The interface serves as a redundant system since it mirrors the LEDs on the Arduino, allowing for troubleshooting if a problem occurs.  Figure 5 shows part of the Processing code which matches the colors of the digital interface to those of the LEDs. The full working Processing code is available in Appendix D. 


	
The song code was derived from the arduino tutorial Melody [2]. The code essentially breaks down into three functions: one function to play the tones, one function to play the notes, and one function to play the tones that are mapped to their respective note. The song that was created consisted of four tones (1126,1063,1001,947). The tones were then converted to “notes” by defining them as arbitrary letters (a, z, b, C). By defining the tones as character “notes,” the tones were easier to keep track of, and thus the song was easier to make edits to. Once the tones and notes were created, a tempo was set so that the song played at a certain rate, and beats were selected for each note. The last note of the song was set to draw out longer than the previous notes. The last note was set to play for 16 beats, while the earlier notes were set to play for 2 or 3. Thus, once the temperature of the liquid reaches the desired temperature, the code enters a “for loop”, and each note is played for its respective number of beats, at the set tempo. The code then resets itself, and waits to be triggered again. Figure 6 below shows part of the song code which names the notes as letters, pairs tone values to the names characters, and corresponds the tones to the note names. The rest of the song code can be seen in the Arduino Code found in Appendix C.  



Conclusion: 

The final product was functional and useful. The thermostat model in its entirety functions properly. The heating pad and the fan turned on and off as needed, according to the temperature range set by the potentiometer. 

A major drawback of the project was that it heated and cooled at a slower rate than what would have been preferred. Initially, the plan was to use a high voltage heater that would plug into a wall outlet and a solid-state relay that would optically isolate a lower and higher voltage circuit. An analog output from the arduino would be used to control the higher voltage source flowing to the high-power heating element, which in turn would heat the contents of the container as needed. However, the idea was red-flagged during assembly as safety concerns came to light. The next attempt involved using a 12-V car port heater but there were no available source combinations to produce the required current.

The team spent time creating the code to help the project along, which help make up for lost construction time. The heating element in the final form of the project operates within a 15 V, 0.5 A range. Due to these restraints, the temperature range is extremely small (~2 degrees Fahrenheit). The cooling fan also cools in the same range when using a 15 V source. To combat this, the resistors were put in contact with sheet metal, on which the wine glass was set. The sheet metal was then exchanged for aluminium foil, which was the best material for expediting the heating process as Al foil quickly transfers heat.

One overall aspect of the project that could have been improved was communication between the team and the advisors. The heater situation could have been avoided if the professor, technician, and team were all on the same page. Throughout the project, the team received different responses from each advisor. One stated that the design was feasible while the other stated that the design was too dangerous and risky. For future projects, the team will ensure that all advisors understand the design and give approval before any parts are ordered to avoid wasting time and money. 

With more time, an LED display could have been created to replace the computer display as a control unity, along with a physical potentiometer. Also, a larger scale system could have been created so that a one-quart jar of Kombucha could actually be fermented using the KTR. With more monetary resources, a better heater could have been purchased and used for the project.  
The use of a physical temperature control system rather than one on the computer would provide isolation of the system from the mainframe(computer) in case of current surges and overheating.

An important aspect the team should have considered was how to ensure an easily working prototype with the resources readily available, ad knowledge gained from labs and class alone, in the event of a catastrophic project failure. In the future, this will be a subject of importance.

References: 


[1] arbonaut. ArboWebForest User's Manual. N.d. 
http://www.arbowebforest.com/android/ArboWebForestUserManual.pdf 
[2] Arduino. Melody. N.d. https://www.arduino.cc/en/Tutorial/Melody
[3] Dimitrov, Konstantin. Arduino Thermometer With DS18B20. N.d. 
https://create.arduino.cc/projecthub/TheGadgetBoy/ds18b20-digital-temperature-sensor-and-arduino-9cc806
[4] JmsDwh. PLAY CUSTOM MELODIES ON ARDUINO. 23 July 2014. 
http://www.instructables.com/id/Play-Custom-Melodies-on-Arduino/
[5] Interaction Umea Wiki. Serial communication between Arduino and Processing. N.d. 
http://www.interactiondesign.se/wiki/courses:intro.prototyping.spring.2015.jan19_20_21

ECE 303--Team 5C
System Overview

The Kombucha Temperature Regulator (KTR) maintains a desired temperature set by the user to ferment Kombucha. The system includes three LEDs (red, blue, and green), two power resistors, a glass container, a piezo speaker, a fan, an Arduino Uno microcontroller, the kombucha_or_bust.ino code, and an apparatus that holds everything together.The Arduino reads and activates different elements in the system to inform the user whether or not the contents in the container are at the appropriate temperature. A digital interface displays the desired temperature and the current temperature of the content and will change colors to match the LEDs. When the desired temperature is achieved, the green LED will turn on, the speaker will sing out, and the heater will turn off. The Arduino will continue to read the temperature to detect any fluctuations. If the temperature drops too low, the Arduino will turn on the red LED to inform the user that the heater has been turned back on to heat up the content. If the temperature exceeds the set temperature, the Arduino will turn on the fan and the blue LED to tell the user that the content is cooling. 


SetUp/Getting Started

Connect the LEDs to a 5 V source and the heater to a 15 V source
Place the glass container on the heater and fill with desired content
Submerge the thermocouple 2 inches into the content
Upload the kombucha_or_bust.ino code to a computer with Arduino IDE software
Connect the Arduino Uno to the computer
Set the potentiometer to the desired temperature 
Compile the kombucha_or_bust.ino code to the Arduino Uno 
Open digital interface to see the temperature of the content
Ensure the heater is running and occasionally check the system 

Warnings and Cautionary Items

To ensure safe use of the KTR, keep all liquids away from the circuit. Only the thermocouple and heater can be exposed to liquid.
Turn off all power sources before touching the circuit.
Troubleshooting 
If the system is not turning on do the following:
Check all power sources and ensure that the LEDs and heater are connected to their respected voltage source
Ensure the Arduino is properly connected to computer
Make sure code compiled properly 
Hit the reset button on the Arduino
Check that all wires are properly connected
If LEDs will not turn on
Check that they have proper orientation 
Replace LED bulbs if needed 

