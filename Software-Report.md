## Software

### Modules

The UI consists of pages for creating, managing, and tracking workout routines. The main page is made up of 3 tabs: Workout, History, and Settings.

#### Workout

The Workout tab is where the user creates routines and tracks workouts. In the paradigm of the app, a routine/workout contains the:

- Workout name
- A list of exercises that make up the workout

An exercise contains the:
- Exercise name
- A list of sets that make up the exercise
- Flags that indicate whether the sets share repetition, weight, and rest information

A set contains the: 
- Number of repetitions
- Weight 
- Rest duration

The Create Workout page consists of a form where the user enters information to create a routine. Upon the form initialization, a routine object is created to represent the workout. Each widget of the form corresponds to an element in the routine object according to the paradigm above. For example, modifications to an exercise widget will directly modify the values within the corresponding exercise. The form also validates the input to ensure each workout is named, contains at least one exercise, and has valid set information for each exercise. 

A user’s workout routines are saved in an unordered map for efficient retrieval. Each routine has an associated UUID to act as the key. This UUID is not visible to the user but allows multiple routines of the same name. 

The View Workouts page will display all the routines that the user has created. Upon initialization, this map is loaded and a list item generated from each entry. Clicking on one will display that routine’s information. Here, the user can edit the routine in a manner similar to the workout creation or delete the routine entirely. They can also begin tracking the workout, which will open the Track Workout page. 

When the workout is beginning to be tracked, its information is passed to the Track Workout service. This ensures that the information is both accessible throughout the app and also persists even when the Track Workout page is no longer displayed. These functionalities are required because the user will interact with the tracked workout in two ways: primarily through the Track Workout page where the complete workout progress is displayed and recorded but also through the Rest Timer widget which appears at the bottom of the Workout Page to indicate the current rest time. Multiple timer services are also running in the background to keep track of the rest duration and elapsed workout duration. 
Within the Track Workout page, the user will execute the workout. The user can either manually or automatically track each set of an exercise. In manual tracking, the user will perform the set without the analysis of the sensors and record how many successful repetitions they completed by tapping on the rep counter. 

The automatic tracking interfaces with the sensor service which provides the most up to date sensor measurements. These measurements are organized in a map, where the key is the name of the sensor node corresponding to the position on the body, and the value is the most recent measurement at that node. Each time new measurements are received, the service will update the map and broadcast an event. The track workout service contains a listener that will listen for these events and will subsequently run an iteration of the exercise analysis. By examining the change in sensor measurements from one iteration to the next, the analysis can determine whether a rep has been successfully completed, and report to the UI to reflect progress.

#### History

The History module displays the results of recorded workouts in both a List and Calendar view. Clicking on a record will enter the View Completed Workout page, where the user can view their results for that workout. While a workout object can represent a template of a routine, it can also represent a completed workout’s results. There are additional nullable fields for maintaining the start date and time and workout duration. Set objects also contain an additional reps completed value. This allows progress to be directly recorded into the same template that is loaded into a Track Workout page and saved in the same format. As a result, the UI for viewing a completed workout can be very similar and functionality can be borrowed when making edits to a completed workout. The completed workouts are themselves saved in a manner very similar to a user’s workout templates. 

#### Settings

Within the Settings module, the user can edit their profile and connect to the Smart Gym sensors. The Bluetooth settings page will display all the Smart Gym sensors in range that are connectable, as well as those that are already connected. This system makes use of the FlutterBlue plugin which takes care of many of the lower level Bluetooth system calls to enable cross platform Bluetooth functionality. Upon opening the Bluetooth settings page, the app periodically listens for newly connected and scanned Bluetooth devices. These results are filtered so that only devices with a preset device name prefix are displayed, ensuring that within the app the user can only interact with Smart Gym sensors. When a device is connected, the app begins listening to the orientation service as named in the Arduino code, and continuously retrieves the measurement data. This data is then passed to the previously mentioned sensor service and made available to the entirety of the app. 

### Software Flowchart
![Flowchart](https://github.com/cherking19/EC463_SmartExerciseSystem/blob/main/images/software_flowchart.png)


#### Dependencies:

- Flutter: A mobile app SDK for building high-performance, high-fidelity, apps for iOS, Android, web, and desktop from a single codebase. (version `sdk: flutter`)
- json_annotation: A library for generating JSON serialization/deserialization code. (version `^4.4.0`)
- shared_preferences: A plugin used for storing key-value pairs on disk. (version `^2.0.8`)
- flutter_blue: A Bluetooth Low Energy (BLE) plugin for Flutter. (version `^0.8.0`)
- cupertino_icons: A Flutter package for using Cupertino icons. (version `^1.0.2`)
- firebase_core: A Flutter plugin for Firebase Core API. (version `^2.3.0`)
- firebase_auth: A Flutter plugin for Firebase Authentication API. (version `^4.1.3`)
- cloud_functions: A Flutter plugin for Firebase Cloud Functions API. (version `^4.0.5`)
- provider: A Flutter package for state management. (version `^6.0.5`)
- intl: A Flutter package for internationalization. (version `^0.17.0`)
- tuple: A Dart library for creating and using tuples. (version `^2.0.1`)
- date_utils: A Dart library for handling date and time operations. (version `^0.2.0`)
- custom_refresh_indicator: A Flutter package for creating a custom pull-to-refresh widget. (version `^2.0.1`)
- uuid: A Dart library for generating UUIDs. (version `^3.0.7`)
- duration: A Dart library for handling durations. (version `^3.0.12`)
- duration_picker: A Flutter package for picking a duration. (version `^1.1.1`)
- statistics: A Dart library for statistical analysis. (version `^1.0.23`)

#### Dev Dependencies:

- flutter_test: A Flutter package for testing. (version `sdk: flutter`)
- build_runner: A package for generating Dart code. (version `^2.1.2`)
- json_serializable: A package for generating code for JSON serialization/deserialization. (version `^4.1.4`)
- flutter_lints: A package for recommended linting rules for Flutter. (version `^2.0.0`)

### Run the Project

#### Cloning the Repository
* Open your terminal or command prompt.
* Navigate to the directory where you want to store the project.
* Type the following command:
git clone https://github.com/cherking19/EC463_SmartExerciseSystem.git

#### Set-up
* Install Visual Studio Code by downloading it from the official website: https://code.visualstudio.com/download

* Install Flutter by following the instructions on the official Flutter website: https://flutter.dev/docs/get-started/install

* Install the Flutter and Dart extensions in Visual Studio Code by going to the Extensions tab and searching for "flutter" and "dart". Install the extensions from the official publishers.

* Open the cloned repository by selecting "Open folder" when prompted or by going to File > Open Folder in the Visual Studio Code menu.

* Open a terminal in Visual Studio Code by going to Terminal > New Terminal in the menu or by using the keyboard shortcut (Ctrl + Shift + `).

* In the terminal, navigate to the root directory of the project by entering the command:

* cd EC463_SmartExerciseSystem

* Run the following command to download the required dependencies:
 flutter pub get


#### Android Device:
   - Enable USB debugging on your Android device. This is typically done by going to Settings > Developer options > USB debugging, and toggling the switch to enable it.
* Connect your Android device to your computer via USB cable.
* Run the command `flutter devices` in your terminal to ensure that your device is detected by Flutter.
* Open your Flutter project in VS Code or Android Studio.
* In the editor, click on the "Run" button or press "F5" on your keyboard.
* Select your connected Android device from the list of available devices, and click "Run" or press "F5" again to build and run your app on the device.

#### Android Emulator:
* Install the Android Emulator using Android Studio or by downloading the Android SDK separately.
* Open the Android Virtual Device (AVD) Manager from Android Studio or by running the command `avdmanager` in your terminal.
* Create a new emulator by selecting a device definition and system image, and configure any additional settings as needed.
* Start the emulator by clicking on the "play" button or running the command `emulator @avd_name` in your terminal, where `avd_name` is the name of your emulator.
* Run the command `flutter devices` in your terminal to ensure that your emulator is detected by Flutter.
* Open your Flutter project in VS Code or Android Studio.
* In the editor, click on the "Run" button or press "F5" on your keyboard.
* Select your running Android emulator from the list of available devices, and click "Run" or press "F5" again to build and run your app on the emulator.

#### iOS Device:
* Ensure that your iOS device is running the latest version of iOS.
* Connect your iOS device to your computer via USB cable.
* Open Xcode and go to Preferences > Accounts to ensure that your Apple ID is added and selected.
* In your Xcode project, select your connected iOS device from the list of available devices.
* Open your Flutter project in VS Code or Android Studio.
* In the editor, click on the "Run" button or press "F5" on your keyboard.
* Select your connected iOS device from the list of available devices, and click "Run" or press "F5" again to build and run your app on the device.

#### iOS Simulator:
* Install Xcode from the App Store.
* Open Xcode and go to Preferences > Components to download and install the iOS Simulator.
* Open the iOS Simulator from the Xcode menu by selecting Xcode > Open Developer Tool > Simulator.
* Run the command `flutter devices` in your terminal to ensure that your simulator is detected by Flutter.
* Open your Flutter project in VS Code or Android Studio.
* In the editor, click on the "Run" button or press "F5" on your keyboard.
* Select your running iOS simulator from the list of available devices, and click "Run" or press "F5" again to build and run your app on the simulator.
