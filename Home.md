# Introduction

There is a steep learning curve for people who want to start an exercise regime, particularly with regard to strength and resistance training. Lacking proper guidance when beginning strength training can lead to developing long-term improper exercise forms, reducing exercise effectiveness and increasing the risk of injury. It thus becomes critical that individuals learn proper exercise form and receive automatic, continuous, and immediate feedback throughout their training. There is currently a gap in this type of training assistance that Smart Gym is designed to bridge. Our approach uses physical accelerometer, magnetometer, and gyroscope sensors positioned on the body to map the body's posture and form during motion, which is then analyzed in real-time to determine form correctness. The final deliverable incorporates these sensors into a comprehensive smart exercise system. Users will attach the sensors to their body and in combination with a mobile application, they will be able to exercise while obtaining feedback about their form. In addition, some other features of the app include storing a history of the user's performance and providing different workout options. Alternative products that offer form feedback typically use camera vision mounted on a stationary device, which can generally only be installed and used in home gyms. The Smart Gym system provides a portable solution for users who wish to receive form feedback in any fitness environment.

People who want to start an exercise regimen often encounter a steep learning curve, particularly regarding strength and resistance training. As with many types of complex workouts, it can be challenging to know where and how to start. Lacking proper guidance when beginning strength training can lead to the development of long-term improper exercise forms that are difficult to correct. Failing to execute a movement with proper form reduces the effectiveness of the exercise and increases the risk of injury. Also, many people get intimidated entering a gym for the first time where it seems everyone already knows what they are doing. Learning exercise forms by viewing images or videos is imperfect, as it can be difficult to notice and remember all aspects of correct movement and presupposes fitness knowledge and experience. Alternatively, experienced instructors or classes can help, but this can introduce prohibitive costs and inconvenience, oftentimes totaling hundreds of dollars over multiple sessions. Furthermore, as people become more experienced and advance to more difficult exercises, form typically suffers. It thus becomes critical that individuals learn proper exercise form and receive automatic and immediate feedback throughout their training when this occurs.

# Final Deliverable

The deliverable of this project is a smart exercise system fully capable of helping beginners advance their form in performing bicep curls. To use the system, the users attach wireless sensors powered by an Arduino Nano 33 BLE at their shoulder and wrist of one of their arms, and in combination with a Flutter app that works for both IOS and Android, they are able to exercise while obtaining feedback about their form. The app and the sensors communicate via Bluetooth Low Energy (BLE). While the user performs a curl, for example, the app tracks the number of repetitions and sets and notifies the user after every repetition if it was correct via haptic feedback. When the user completes a repetition with the correct form, the nodes attached to their arms vibrate. In addition, other features of the app include storing a history of the user's completed workouts, the dates when they were completed, and the ability to modify them in case the user made an error in the chosen exercise.

Although we only completed one exercise, our system is scalable to add additional exercises. The nodes of the system are standard and can be configured by the user to work for any part of the body. This makes it easier to scale up the number of exercises as the same nodes can be used for all of them. In regards to the software, we used a map data structure that automatically adds a new element to it as additional nodes are connected to the app.
	
# Software: User Interface

The UI consists of pages for creating, managing, and tracking workout routines. Three of the most important pages are the Workout tab page, the History tab page, and the Create Workout page. The Workout tab consists of 3 buttons, Create Workout, View Workouts, and Exercises. The History page displays information about previously completed workouts. Some of the information includes when they were completed, the number of repetitions and sets, and the weight used in the exercises. Finally, the Create Workout page displays the options available to create workouts. The user can choose from available exercises, the number of repetitions and sets, and the weight used in every set.

![UI](https://user-images.githubusercontent.com/69377428/236736572-92e1014e-f5d7-4fe9-bbbd-4cca340adeae.jpeg)

Figure 2 - from left to right: the Workout page, History page, and Workout Creation page
	
# Hardware: Electronics

The Smart Gym hardware consists of sensor nodes that connect to the phone via Bluetooth. Each sensor node contains electronics centered around an Arduino Nano 33 BLE and a PCB, enclosed in a 3D-printed enclosure.

The power circuit is designed to turn on the Arduino when the button is pressed and shut down the Arduino after some amount of time has passed. The circuit achieves this using MOSFET transistors. The haptic motor circuit uses a BJT transistor, to control the current through the haptic motor. Through the Arduino software, the motor can be turned on and off when it receives a signal from the mobile app.

![Final Node](https://github.com/cherking19/EC463_SmartExerciseSystem/blob/main/IMG_1004.jpeg)

Final Prototype of the Nodes of the System

We 3D printed the enclosures of our system with Black PLA material, as shown in the picture above. We used a rubber band to indicate the target area of each of the nodes. Specifically, they were either for the wrist or the shoulder for the bicep curl exercise.

# Things We Wished We Knew Earlier About

There are available devices online that perform a very similar function to the nodes that we designed and built for our system. Instead of designing and building the nodes ourselves, we wish we would have known about these devices. These devices have a significantly smaller scale factor and perform the sensor collection and Bluetooth functions that are needed by the system.

# Valuable Lessons Learned

From the beginning, we decided to use Bluetooth as the communication protocol for our system. First, we started to build a Bluetooth API ourselves by using the ArduinoBLE library (https://www.arduino.cc/en/Reference/ArduinoBLE). Nevertheless, we quickly realized that this would be a large amount of work and that it was very likely that a similar API for BLE support already existed. After some research, we discovered FlutterBlue (https://pub.dev/packages/flutter_blue_plus), a Bluetooth plugin for Flutter.

# Tips for Future Development

As we added additional features to the app, we ran into problems due to their compatibility with the versions of Android and IOS. It is important to ensure that new features added to the app are not deprecated for both IOS and Android. Near the end of the Spring semester, we added a new feature that caused the app to stop working for Android.

