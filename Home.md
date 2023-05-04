Welcome to the backup wiki!
## 7.1 PUGH CHART:
| DESIGN OBJECTIVES | WEIGHTS | VAIBHAV | TUSHAR | VASUKI | AFZAL | ABHISHEK |
|:-----------------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| Safety                 | 7 | 0 | 0  | 0  | 0  | Datum |
| Ease of use            | 9 | + +| +  | 0  |  - | Datum |
| Portability            | 6 | + | +  | + | 0 | Datum |
| Use of standard parts  | 6 | + | +  | +  | 0| Datum |
| Cost                   | 8 | 0 | +  | 0  |  0 | Datum |
| Aesthetic              | 2 | 0 | +  | -  | +  | Datum |
| Automatic                 | 8 | + +| +  | +  | - | Datum |
| Score(+)               |  | 46 | 39  | 20 | 2  | 0 |
| Score(-)               |  | .. | ..  | ..  | 8 | 0 |
| Total                  |  | 46 | 39 | 20  | -6 | 0 |

## 7.2 JUSTIFICATIONS FOR SCORE:

Design No. | Objective | Score Allocated | Justification for the Score
-- | -- | -- | --
1 | Safety | 0 | There is no safety measures are taken
||Ease of Use | + | It is easy to use because it is automatic
||Portability | + | It is easily portable
||Use of Standard Parts | + | In this design they used Microcontroller and servo motors.
||Cost | 0 | Cost same as reference design
| |Aesthetic            |0 |not aesthetically pleasing||
|  |Automatic|"-" ||It is not automatic and needs manual work|
2 | Safety | 0 | There is no safety measures are taken
||Ease of Use | ++ | It is easy to use because it is automatic
||Portability | + | It is easily portable
||Use of Standard Parts | + | In this design they used Microcontroller and servo motors.
||Cost | + | Its cost is low compare to reference design
| |Aesthetic            |+||It is good looking|
|  |Automatic|+||It is automatic |
3 | Safety | 0 | there are no safety measures
||Ease of Use | 0 | it is not easy to use as it is not automatic
||Portability | + | It is easily portable
||Use of Standard Parts | + | In this design they used Microcontroller and servo motors.
||Cost | 0 | same cost
| |Aesthetic            |-|it is not aesthetically pleasing  ||
|  |Automatic|+||It is automatic|
4 | Safety | 0 | there are no safety measures
||Ease of Use | - | it is not easy to use as it is not automatic
||Portability | 0 | very heavy
||Use of Standard Parts | 0 | there is no standard parts used except dc motor
||Cost | 0 | cost is same compared to reference
| |Aesthetic            |"+" |Design is relatively more aesthetic.||
|  |Automatic|"-" |The process is more automatic.| It is not automatic and needs manual work|



# Design 1

![dfbb148c-458f-4ea1-9941-7ab274f2f89e](https://user-images.githubusercontent.com/130587277/236148239-8511fd35-b5dd-43e1-8aaf-53f892866551.jpg)
877.jpg)
# Design 2
![26f7e180-9759-4533-8de0-49815efa39dc](https://user-images.githubusercontent.com/130587277/235826304-41c3f459-6cf9-4fe6-a130-c6cb774fadae.jpg)
# Design 3
![IMG_20230503_083714](https://user-images.githubusercontent.com/130642355/235825990-52011823-7364-464c-b1e4-241c70787377.jpg)
# Design 4
![photo_2023-05-02_22-06-53](https://user-images.githubusercontent.com/130578270/235824977-b0cd7410-7852-4bf1-abac-5113802d2f55.jpg)
# Design 5
![WhatsApp Image 2023-05-04 at 14 21 31](https://user-images.githubusercontent.com/130578270/236158213-9964f612-e5ec-40da-9134-afd0de893e92.jpg)




# Establishing Functions:
## Functions:
* Store Cement, Sand and Gravel.
* Dispensing materials into container.
* Mixing materials.
* Speed control.

# Function tree:

![Screenshot (4)](https://user-images.githubusercontent.com/130587277/234347570-4717ffe2-c3cb-4051-8593-af4d1f5af81d.jpeg)


#  Establishing Means: 
## Morphological Chart:
|S.no|Functions|Mean 1|Mean 2|Mean 3|
|----|---------|------|------|------|
|1|Turn ON|Physical Button|Capacitive Button|Remote|
|2|System ON/OFF|LED Display|Buzzer|LED indicator|
|4|Store Gravel, Sand and Cement in a container|Box with opening and closing base|Hollow Cylinder||
|4|Pour Gravel, Sand and Cement in a container|Stepper Motor, we can open base of container|Stepper Motor, we can rotate container||
|5|Mix the components in the container| Using a belt, motor and drum |Using Wheels, motor and drum||
|6|Indicate process completion| LED Display| Buzzer |LED indicator|
|7|means of rotation of dc motor to mixer |conveyor belt| chain socket| gears|


SUBFUNCTIONS


Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4
-- | -- | -- | -- | --
Dispensing materials into container. | servo motor | servo motor | Manual | servo motor
Storage | cylindrical container | cylindrical container | none | cylindrical container
Mixing materials. | spiral blades | vertical blades | vertical blades | vertical blades
motor used | dc motor | dc motor | dc motor | dc motor
speed control | micro controller | micro controller | micro controller | micro controller




# Problem Definition 4.1:
* Need statement: Concrete mixing machine.
* Designers: Vasuki, Tushar, Afzal, Abhishek, Vaibhav.
* Client: Our Guide Ashwin
* User: Construction workers

## Client and Designer Interaction:

|Sl.No| Questions | Answers | Objective | Function | Constraint|
|----|---------|------|------|------|------|
|1 | What should be size of machine? | 2x2x2 ft | O |   |  |
|2 | What should be the weight the machine? | under 2kg |   |   | C|
|3 | What should be the budget of the machine? | Below 5000Rs |   |   | C|
|4 | What should be the mode of the machine? | Semi-Automatic |   | F |  |
|5 | What is the type of Power source? | AC Electrical Supply | O |   |  |
|6 | How many Units are required? | One |   |   | C
|7 | What task/role it should automate? | It should create concrete with given ratios of materials. |   | F |  |
|8 | Should it be portable? | Yes | O |   |  |
|9 | Do you want battery backup? | No | O |   |  |
|10 | How do you want it to be controlled? | Manually and remote controlled |   | F |  |
|11 | What additonal features you want? | Indicator |   | F |  |
|12 | Should the parts be replacable? | Yes | O |   |  |
|13 | Where will it be placed ? | Outdoors. | O |   |  |
|14 | What are the working conditons? | Normal Climatic Conditions. | O |   |  |
|15 | Do you want it to be waterproof? | Yes |   | F |  |
|16 | Cooling time for machine if it gets heated? | 30 mins after 4-5hrs of continuous work |   |   | C|
|17 | Do you want different modes? | Yes | O |   |  |
|18 | What color do you want it to be? | Any colour | O |   |  |
|19 | Under what time should the task be completed? | depends on the work assigned maximum 30min | O |   |  |
|20 | How much kilo of load the machine should work with? | 1-2 kilos |   |   | C|


## Objectives:
* Compartment to store sand ,cement and gravel.
* Work at a fast pace.
* Portable.
* Aesthetically pleasing.
* Parts should be easily replaceable.
* Semi-Automatic.
* Create concrete with given ratios of materials.
* Manually and remote controlled.


# Problem definition 4.2: 
The machine should mix sand, cement, and water to produce ready concrete mix. This machine should be portable and should work at a fast pace to optimize productivity. Additionally, the machine should run on A.C. supply and it should run for extended periods of time. To improve functionality and convenience, the machine should also include a built-in compartment for storing sand, cement, and rock. Also the machine should be aesthetically pleasing. Finally, the parts should be easily replaceable .

## Constraints 
* Priced under 5000Rs.
* Weigh under 2kg.
* Cooling Time Under 30 minutes.
* Run continuously for 4Hrs at least. 
* Should Handle load up to 2kg.

# Problem definition 4.3: 
The machine should be priced under Rs.5000. It should also weigh under 2kg, allowing for easy transportation. Additionally, the machine should have a cooling time of under 30 minutes to ensure that it can be used continuously without overheating. The machine should run continuously for at least 4 hours. Furthermore, the machine should be capable of handling a load of up to 1kg. 


## Functions:
* Store Cement, Sand and Gravel.
* Dispensing materials into container.
* Mixing materials.
* Speed control.


# Problem definition 4.4:
The machine should be semi-automatic and capable of creating concrete mix with given ratios of materials. Additionally, the machine should have both manual and remote-control capabilities. To ensure durability and longevity, the machine should be waterproof. 


# Problem definition: 
Design a semi-automatic machine that can automate the process of mixing concrete with given ratios of materials. The machine should be 2ftx2ftx2ft in size . The budget for this machine should be below ₹5000 and it should operate on AC electrical supply. It should also be controllable both manually and remotely and have a cooling time must not be longer than 30 minutes after 4-5 hours of continuous work. The machine will be placed in an outdoor environment . It should also be able to dispense materials and should have a speed control .




# Need Statement: Cement Mixing Machine
Mixing of cement is a laborious work and it can be easily automated by a machine. Design a solution to automate it and remove this task from labor's task.

 



|Sl. No.| Components | Mechanism/working principle Identified| Links|
|1|Arduino|It controls all the components|https://www.arduino.cc/|  
|2|AC Motorized Impellers| It acts as a rotating heat sink, allowing for excellent heat dissipation and efficient motor cooling.|https://www.mechatronics.com/products/ac-motorized-impellers.php|
|3|DC motor| They are commonly used in robotic applications instead of AC motors|https://www.automate.org/blogs/benefits-of-dc-motors-and-why-they-re-great-for-robotics|
|4|TDA2030 audio amplifier| It is used to reproduce input audio signals at sound-producing output elements|https://www.hnhcart.com/blogs/sensors-modules/tda2030-audio-amplifier|
|5|Perfboard|Perfboard is a material for prototyping electronic circuits (also called DOT PCB).|https://www.digikey.com/en/maker/blogs/2022/start-building-cleaner-perfboard-projects-using-these-simple-tips|
|6|Micro controller|Micro controller is used to controller all other electronic devices like servo motors and Dc motors.|https://docs.arduino.cc/learn/starting-guide/whats-arduino|
|7|Dc motor|Dc motor used to rotate blade to mix the things (like cement, sand, stone).|https://www.iqsdirectory.com/articles/electric-motor/dc-motors.html#:~:text=A%20DC%20motor%20or%20direct,is%20created%20in%20its%20stator.|
|8|Servo motor|It is used in working mechanism of flaps.|https://circuitdigest.com/article/servo-motor-working-and-basics|
|9|Jumper wires|It is used to connect different electrical components.|https://blog.sparkfuneducation.com/what-is-jumper-wire|
|10|5 volt Adaptor|It is used to provide power supply to electronic components.|https://www.sunelectronics.co.in/5V-2A-DC-Power-Supply-Adapter|
|11|Screws|It is used to hold foam boards.|https://eschooltoday.com/learn/the-screw/|
|12|Conveyor belt|It can use to rotate the drum.|https://www.iqsdirectory.com/articles/conveyors/belt-conveyors.html#:~:text=What%20is%20a%20Belt%20Conveyor,the%20items%20using%20a%20belt.|
|13|DC motor|They are commonly used in robotic applications instead of AC motors|https://www.automate.org/blogs/benefits-of-dc-motors-and-why-they-re-great-for-robotics|
|14|TDA2030 audio amplifier|It is used to reproduce input audio signals at sound-producing output elements|https://www.hnhcart.com/blogs/sensors-modules/tda2030-audio-amplifier|



| Name | Roll No. | USN |
|------|----------|-----|
| VASUKI A NAIK | 708 | 01fe22bcs008 |
|  MOHAMMED AFZAL RAZA YELLAPUR | 760 | 01fe22bec047 |
| SIDDHAROODH ABHISHEK B BUDNI| 759 | 01fe22bec134 |
| TUSHAR KATTISHETTAR| 709 | 01fe22bcs009 |
| VAIBHAV V PAVASKAR| 740 | 01fe22bec091 |