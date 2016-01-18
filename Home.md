The android-matlab-navigation project allows for MATLAB real-time visualization/processing of Android mobile phone IMU/GNSS sensor data.

# Installation and Quickstart

## Requirements

This project requires MATLAB. The code is maintained under the newest version of MATLAB available. Make sure you have correctly installed MATLAB before starting this guide. The code was tested in two MATLAB platforms (Windows, Linux).

This project also requires GIT, a version control software available in Windows/Linux. 

## Installation (desktop side)

Download the project from the author's git repository.
```
git clone https://github.com/lustosa-leandro/android-matlab-navigation.git
```

## Installation (mobile phone side)

Download from Android's app store the following free app: IMU+GPS-Stream, by Axel Lorenz. This is a third-party software for streaming Android data by UDP.

## Configuring 

Make sure the desktop and the mobile phone are connected to the same wifi network. The author's preference is to create a hotspot on the desktop that the mobile phone can connect to.

In the 'Toggle Sensors' tab of IMU+GPS-Stream, make sure accelerometer, gyroscope, magnetic field and GPS Position are checked and correctly showing up data (there might be incompatibilities with your phone and here is the place to test it). Go to 'Preferences' tab and configure desktop IP address with a 5555 target port. Choose a desired update frequency and mark down the 'UDP Stream' checkbox. Finally, press 'Switch Stream'.

On the desktop side, open MATLAB and change the working folder to the android-matlab-navigation main project folder. Receive the data by means of the connect.m function. For example, given a mobile phone with IP 192.168.0.103:

```Matlab
connect('192.168.0.103', 5555) 
```

If everything went well, mobile phone sensors data should appear in real-time in a figure.

Press 'exit' button to quit the streaming. 

# Navigation algorithm exercise

The current version of this project is a do-it-yourself hands-on laboratory exercise for ISAE undergraduate students, which is part of the course 'Introduction to Guidance, Navigation and Control', designed for ISAE students enrolled in the International Micro Air Vehicle Competition.

The objective of this laboratory is to experiment different low-cost navigation techniques by means of easily available mobile phone sensors. The students should fill in the 'attitude_estimator()' function in the end of the connect.m file.

Good luck!