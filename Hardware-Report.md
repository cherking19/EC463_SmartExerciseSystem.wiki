# Smart Gym Hardware

The Smart Gym hardware consists of sensor nodes that connect to the phone via Bluetooth. Each sensor node contains electronics centered around an Arduino Nano 33 BLE and a PCB, enclosed in a 3D-printed enclosure. 

Circuit schematic for Smart Gym Node, including the Arduino Nano 33 BLE, the power control circuit (left), and the haptic motor circuit (right):

## ![Image](https://github.com/cherking19/EC463_SmartExerciseSystem/raw/main/hardware/hw_NANO33BLE/circuit.png)

Assembled sensor node, with Arduino Nano 33 BLE connected to haptic motor and power control circuits via PCB:

## ![pcb_assembled](https://github.com/cherking19/EC463_SmartExerciseSystem/raw/main/hardware/pcb_assembled.png)

## Power Control Circuit

The power control circuit is designed to allow the user to power on the device with a single button press. The device will then remain powered on until the arduino sends an "off" signal (High/3.3V) from pin D12. This will cut off current from the connected Voltage Source (In this case, a 9V battery), and power off the arduino. 

The first transistor (top) connects the +9V source to the VIN pin and has its gate connected to a button connected to the 9V source. When this button is held, 9V is connected to the gate, turning on the first transistor and allowing voltage to pass into VIN. As a result of the pass-transistor characteristics of the NMOS, VIN has a resulting voltage of 7.5V (9V-Vthreshold) (Vthreshold=2.5V). Then, as the Arduino is powered on, the 5V pin will output +5V, which will keep the transistor’s gate voltage above the threshold, even when the button is released. While the voltage on the gate is above 5V, the diode prevents current from flowing backward into the 5V pin. If the gate’s voltage drops below 5V, current can flow through the diode, so the gate is always maintained at at least 5V. 

While the device is powered on, D12 will be set to LOW, keeping the lower transistor closed. However, when the device will power off, D12 will be set to HIGH, turning on the second transistor. This pulls the first transistor’s gate to 0V, turning off the first transistor, and disconnecting VIN from the battery. The resistor between the 5V pin and the first transistor’s gate is included to allow a voltage drop between the pin and the gate, which allows the gate to be pulled to 0V without drawing too much excess current from the 5V pin.

This method powers on/off the device as soon as the button is pressed / the HIGh signal is sent to the second transistor.

## Haptic Motor

The haptic motor circuit uses a BJT transistor, which is modulated by current, rather than voltage. For this, we simply connect the transistor’s C and E pins between the 9V battery and the motor and ground. The gate is connected to the Arduino’s D11 pin through a resistor used to reduce the haptic feedback intensity. Setting D11 to HIGH for a brief amount of time will cause the node to vibrate.


## PCB

To connect the electronics, we used a printed circuit board (PCB) designed in EAGLE, based on our circuit diagram. The board schematic describes the wire connections between our electronic components and the locations of our components on the board. This is a 2-sided PCB, measuring 34.3mm by 49.5mm, and 1.6mm thick. 

PCB Schematic:
## ![pcb](https://github.com/cherking19/EC463_SmartExerciseSystem/raw/main/hardware/pcb.jpg)

In the enclosure, the battery will be placed adjacent to the PCB, with the charging port on the same side as the Arduino’s USB port. The battery’s dimensions are 48.5 mm × 26.5 mm × 17.5 mm, so the electronics will fit within a 52mm × 50mm × 30mm enclosure. The haptic motor can be taped along the inside of the enclosure after soldering the electronics. 


## Enclosure

## Power

For our nodes, we  are using a rechargeable 9V-battery with 1300mAh of charge. Before selecting the battery capacity type, we tested the current draw using our protype circuit:

Current Draw for prototype:

* when powered off but connected to battery: leakage current of 16-28 mA
* when power on button held: 400mA
* when device powered on and button released: 133-175mA (oscillating due to haptic motor)

Power:
* assuming a constant current of around 170mA,
* 170mA*9V = 1.53 watts

Charge time based on battery capacity: 
* 1300mAh*9V / 1.53W = 7.64 hours

## Arduino code:
In addition to library manager libraries, you must incude: https://github.com/FemmeVerbeek/Arduino_LSM9DS1
library manager libraries: Adafruit_AHRS, ArduinoBLE

The Arduino code uses the Adafruit AHRS library to measure the on-board LSM9DS1 sensors and calculate 3-D orientation (yaw, pitch, and roll). This is then passed to the mobile app via bluetooth. In order to ensure the measurements' accuracy, we used the Arduino_LSMDS1 library's calibration tools, to configure the offsets for the accelerometer, gyroscope, and magnetometer. Throughout the desing process, we continually recalibrated the sensors, as the configuration of the electronics and enclosure had a great effect on the magnetif field measurements from the sensor. The calibration tools are included in the hardware folder, and a text file containing previous calibration results is included as well. 

NOTE: In order to use the 5V pin, you must solder the VUSB pad

## BOM
| Item                    | Cost   | Quantity   | Total Cost |
| ----------------------- | ------ | ---------- | ---------- |
| Arduino Nano 33 BLE     | $31.00 | 10         | $310.00    |
| 9V rechargable battery  | $5.50  | 4          | $21.99     |
| Haptic vibration module | $2.00  | 10         | $20.00     |
| Sensor Packgingg        | $2.50  | 10         | $25.00     |
| 8 leg/arm straps        | $10.00 | 1          | $10.00     |
| headband strap          | $0.80  | 1          | $0.80      |
| torso strap             | $0.80  | 1          | $0.80      |
| Sensor device Case      | $10.00 | 1          | $10.00     |
| PCB                     | $1.46  | 10         | $14.64     |
| MOSFET                  | $1.10  | 20         | $21.98     |
| BJT                     | $0.20  | 10         | $1.95      |
| Diode                   | $0.15  | 10         | $1.50      |
| Button                  | $0.13  | 10         | $1.25      |
| Resistor                | $0.03  | 20         | $0.60      |
|                         |        |            | $0.00      |
|                         |        |            | $0.00      |
|                         |        | Total Cost | $440.51    |

## Computer-Aided Design (CAD) of the Enclosure

We 3D printed the enclosure for the nodes of our system. The enclosure consisted of mostly 3 parts: the main case, a base, and a lid. A picture of the enclosure is shown in the image below.

![5464AC7B-DD41-4B2A-A27D-EAC522F258D7](https://user-images.githubusercontent.com/69377428/236658564-2c217de9-4881-4337-b0da-3261e2677f81.jpeg)
- Image of CAD of Enclosure

From the bottom to the top of the image, the first item is what we refer to as the main case. It has holes for the charging port of the battery and for the port of the Arduino. Also, it has a hole for a switch that we use to turn the node on and off. Next is the base. This is a separate compartment that we designed to give space for a strap to attach the node to the user's body. Finally, the final part is the lid located at the top of the image, and we use it to close the enclosure. We attach it to the main case by using screws at its four corners. Inside the enclosure, we added pieces of sponges to secure all the electronics.