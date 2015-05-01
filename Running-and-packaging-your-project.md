This article will show you how you can run your application from the command line and package it for distribution for the different platforms!

## Contents ##
* [**Running**](#running-the-project)
 * [Running on Desktop] (#running-the-desktop-project)
 * [Running on Android] (#running-the-android-project)
 * [Running on iOS] (#running-the-ios-project)
* [**Packaging**](#packaging-the-project) 
 * [Packaging Desktop](#packaging-for-the-desktop)
 * [Packaging Android](#packaging-for-android)
 * [Packaging iOS](#packaging-for-ios)
* [**Common problems**](#common-problems)

## Running the project ##
NÖN let's you easily run a project from the commandline. Just use the non command specify your target platform and the run command for that platform.

[**Desktop**](#running-the-desktop-project) - [**Android**](#running-the-android-project) - [**iOS**](#running-the-ios-project)

### Running the desktop project ###
`non start desktop`

This compiles your core and desktop project, and runs the desktop starter. The working directory is the android project's assets folder!

### Running the Android project ###
`non start android`

This task will create a debug APK of your application, install it on the first connected emulator or device and start the main activity.

### Running the iOS project ###
`non start ios`

This command will launch your app on an iPhone simulator. Note that the first time you run your iOS project, the compilation will take a long time. Compilation time will decrease significantly on subsequent runs!

## Packaging the project ##
Every platform has a different kind of distribution format. In this section we'll see how we can generate those distributions via Gradle.

[**Desktop**](#packaging-for-the-desktop) - [**Android**](#packaging-for-android) - [**iOS**](#packaging-for-ios)

### Packaging for the desktop ###
`non build desktop`

This will create a runnable JAR file located in the `build/desktop/` folder. It contains all necessary code as well as all your art assets from the android/assets folder and can be run either by double clicking or on the command line via `java -jar jar-file-name.jar`. Your audience must have a JVM installed for this to work. The JAR will work on Windows, Linux and Mac OS X!

### Packaging for Android ###
`non build android`

This will create an unsigned APK file in the `build/android/` folder. You can install this APK file on any Android device that allows [installation from unknown sources](http://developer.android.com/distribute/open.html#unknown-sources). For distribution on the Google Play Store you have to .sign your APK. See [[Signing your application]] guide.

### Packaging for iOS ###
`non build ios`

This will create an IPA in the `build/ios/` folder that you distribute to the Apple App Store. You can follow Apple's guide on [app store distribution](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/Introduction/Introduction.html)

## Common problems ##

**Important**: If you are encountering any sort of problem, try running `non clean` to clean all temporary data, most of times this simple task can solve it.

  * **non.jar file not found or permission denied*** - If you are facing this problem and you are running Linux, try to put `sudo` before your commands or login as superuser
  * **Build failing with `moonc` error** - Can happen on Windows. Just run `luarocks remove moonscript` and download latest [MoonScript Windows binaries](http://moonscript.org).
  * **Build failing without any message** - Just run your task again like this `non -d <task>` where -d is debug switch and <task> is your task name. For example to build your project with debugging enabled, simply run this `non -d build`
  * **AVG** - When running `build desktop` antivirus will cause this to fail. Add an exception to your antivirus to allow access.
  * **Cannot build for iOS** - To make games for iOS you will need to own Mac (thanks to apple). See [[Getting started]] guide.