## 1.1 PROBLEM DEFINITION

Need statement :   A penguin Bot is a bio inspired robot designed to imitate the movement , behavior , and  appearance of a real penguin . It is usually built using motors, sensors , and a microcontroller to create waddling movement  , wing flapping and sometimes sound or light interactions .

|SL.NO|QUESTIONS|ANSWERS|OBJECTIVE|FUNCTION|CONSTRAINT|
|-----|---------|-------|---------|--------|-----------|
|1|What animal would you prefer?|Penguin|Yes|
|2|What functions should the bit perform?|Waddling locomotion, pecking of head, wing movement and sound imitation||Yes|
|3|What should the penguin look/feel like?|Stylized, friendly, matte finish, soft edges|Yes|
|4|How tall must it be?|Around 20cm|||Yes|
|5|How heavy should it be?|Less than 1kg|||Yes|
|6|How many degrees of freedom (DoF)?|3|||Yes|
|7|How should it locomote?|Real legged waddling||Yes|
|8|What is “waddling”?|Alternating lateral weight shift with short forward steps; visual pitching of body||Yes|
|9|How fast should it move?|Walk speed ≈ 0.05–0.15 m/s|||Yes|
|10|How long should battery last?|3 hours|||Yes|
|11|What battery type/voltage?|Rechargeable Li-ion/Li-poly 7.4–3.7 V|Yes|
|12|How loud can it be when making sound?|Max 60–75 dB|||Yes|
|13|What sensors are to be used for obstacle/person detection|Ultrasonic|Yes|
|14|Range for presence detection?|0.5-5m|||Yes|
|15|What happens when an obstacle is detected?|Stop further movement||Yes|
|16|How should pecking be implemented?|Small neck actuator with limited stroke and soft stop||Yes|
|17|How should wing flapping look?|20°–60° sweep per wing with slight asynchronous timing||Yes|
|18|Is waterproofing required?|Not required|Yes|
|19|Maximum production cost target?|Less than Rs.5000|||Yes|
|20|How will sound playback be achieved?|Small amplifier + speaker, preloaded audio files||Yes|
|21|How does bot maintain its balance while walking?|Passive low centre of gravity|

## 1.2 Basic survey and requirements

|SLNO|Observation from Surveys|Requirements|
|----|------------------------|------------|
|1|Weight of machine |It should be less than 1kg and easy to carry and portable|
|2|Number of hours the mechatronic model should run |The machine should work atleast for 3 hours |
|3|Budget|Machine should be built with minimum budget with 5k|
|4|Materials to be used|Materials used to build must be non toxic and light weight|

## 1.3 identify objectives

|SLNO|OBJECTIVES|
|----|----------|
|1|Machine should be light weight  and plastic in foam|
|2| Ultrasonic sensors are used in this bot|
|3|Arduino , ESP32 type of microcontrollers are used.|1. 
|4|Machine should be user friendly|
|5|Machine should be portable|

### 1. **Problem definition version 1.1:-**
Design a light weight and plastic in foam penguin bot, which contains different types of sensors and microcontrollers . It should be portable and user friendly.

## 1.4 Identify constraints**

|SLNO|CPNSTRAINTS|
|----|-----------|
|1|Machine should be weighed less than 1 kg|
|2|Machine is dimensions around 12-18 cm|
|3|Budget of the bot should be around 5k|
|4|The dependent terrain it can be used is flat surface|
|5|Machine should be used continuously for 3 hours|
|6|The voltage should be around 7.4 volts|

### 2. **Problem definition version 1.2:-**
Design a light weight and plastic in foam penguin bot, containing  different types of sensors and microcontrollers. It should be portable and user friendly. it should be weighed less than 1 kg and dimensioned around 12-18 cm and it should cost around 5k. It should be performed on flat surface only. Ensuring that the bot should use up to 7.4 volts of voltage. The machine bot should have work up to 3 hours. 

## 1.5 Establish Functions**

|SLNO|FUNCTIONS|
|----|---------|
|1|Movement of head and legs|
|2|Flapping of wings and making sound|
|3|Using limited battery capacity|
|4|Balanced  using servo motors and controlled motor|
|5|Bot is controlled using autonomous mode|
|6|Main function is to mimic the things of movement and making sound|
|7|It can used through sensor integration, motors and controllers working in mechatronics|

### 3. **Problem definition version 1.3:-**
Design a light weight and plastic in foam penguin bot, containing different types of sensors and microcontrollers. It should be portable and user friendly. it should be weighed less than 1 kg and dimensions around 20cm and it should cost around 5k. It should be performed on flat surface only. Ensuring that the bot should use up to 7.4volts of voltage. The machine bot should have work up to 3 hours. The mechatronic penguin model is designed to autonomously replicate characteristic penguin behaviors such as waddling motion, wing flapping, head pecking, and vocal imitation. It integrates sensors, actuators, and control systems to coordinate these movements and sound responses efficiently within a limited power supply using servo and DC geared motors. The system operates in autonomous mode, utilizing sensor feedback for presence detection and obstacle avoidance. This model serves as an effective educational and research tool for demonstrating the interdisciplinary applications of mechatronics, including motion control, sensor integration, and energy-efficient actuation.


