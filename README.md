# Sensor Overview

## Description
This Android application lists and displays the available sensors on a physical Android device. It is intended as an educational tool to demonstrate the use of Android’s sensor APIs in native applications. The app can also be used to explore which sensors might be relevant in clinical or experimental contexts (e.g., Parkinson’s disease monitoring).

---

## Features
- Lists all available sensors on the device
- Displays sensor types and relevant metadata
- Simple and lightweight debug-mode APK
- Compatible with Android SDK Platform 34

## File Structure
```bash
8-sensor-overview/
├── app/
│   └── build/outputs/apk/debug/app-debug.apk   # Built APK file
├── build.gradle                                # Gradle build config
├── settings.gradle                             # Gradle settings
└── README.md                                   # Documentation
```

## Requirements
- JDK 17
- Gradle
- Android SDK (e.g. Platform 34, Build-Tools 33.0.1)
- A physical Android device with USB debugging enabled

## Setup & Installation

1. Clone the repository:
   ```sh
   git clone https://gitlab.fhnw.ch/david.herzig/androidsensoroverview.git
   cd androidsensoroverview
   ```

2. Set environment variables (in `~/.zshrc` or `~/.bash_profile`):
   ```sh
   export ANDROID_HOME=$HOME/Library/Android/sdk
   export PATH=$PATH:$ANDROID_HOME/emulator
   export PATH=$PATH:$ANDROID_HOME/tools
   export PATH=$PATH:$ANDROID_HOME/tools/bin
   export PATH=$PATH:$ANDROID_HOME/platform-tools
   ```

3. Load the updated config:
   ```sh
   source ~/.zshrc
   ```

4. Build the APK:
   ```sh
   gradle clean
   gradle assembleDebug
   ```

5. Install the APK:
   ```sh
   adb install app/build/outputs/apk/debug/app-debug.apk
   ```

6. Launch the app on your device.

## Questions:
- What type/model of Android device are you using?
	- Galaxy A15 
- How many sensors are available?
	- 26
- List all the available sensors.
	- LIS2DLC12 Accelerometer
	- MXG4300S Magnetometer
	- TCS3701 Light
	- MXG4300S Magnetometer Uncalibrated
	- Significant Motion
	- Step Detector
	- Step Counter
	- Tilt Detector
	- Pick Up Gesture
	- Device Orientation
	- Scontext
	- TCS3701 Light CCT
	- Call Gesture
	- Wake Up Motion
	- TCS3701 Auto Brightness Sensor
	- Pro Tos Motion
	- Device Orientation Wake Up
	- SBM
	- Hover Proximity
	- Touch Pocket
	- SX9385 Grip sensor Grip Notifier Sensor
	- Motion Sensor
	- Ear Hover Proximity Sensor (ProToS)
	- Camera Light Sensor
	- Samsung GeoMagnetic Rotation Vector Sensor
	- Samsung Orientation Sensor
- Which sensor could be used to measure Parkinson’s disease symptoms?
	- The accelerometer measures linear acceleration and can detect tremor frequency/amplitude and movement patters. 			   

## Author
Agata Krzyżaniak