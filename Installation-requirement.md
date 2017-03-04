# Welcome to the easyAccess wiki!

## Installation requirement
The following development tools are required:
* NodeJs for the application server [NodeJS](https://nodejs.org/en/)
* Android Studio SDK for library compilation [Android Studio](https://developer.android.com/studio/install.html)
* JAVA - Android Studio SDK requires a JDK > 1.8 (Oracle Java) - [JDK 1.8]
(http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## Cordova & Ionic installation
Using a command prompt or a terminal, Install Cordova on your platform (g for global) by typing:
`$ npm install -g cordova` 

Installing Ionic on your platform (g for global)
`$ npm install -g ionic`

NOTE To check the details of your installed ionic, simply run
`$ ionic info`

`******************************************************
Your system information:

Cordova CLI: 6.5.0
Ionic CLI Version: 2.2.1
Ionic App Lib Version: 2.2.0
ios-deploy version: Not installed
ios-sim version: 5.0.13
OS: macOS Sierra
Node Version: v6.9.2
Xcode version: Xcode 8.3 Build version 8W132p
******************************************************`

## Compiling & Running the repository for your platform
### IOS Platform
The sources files are under the folder `src`.

To compile the sources for IOS platform:
`ionic build ios`

To run the application
`ionic serve -l`

### Android Platform
The sources files are under the folder `src`.

To compile the sources for IOS platform:
`ionic build android`

To run the application
`ionic serve -l`
