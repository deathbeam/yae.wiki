This article will show you how you can run your application from the command line and package it for distribution for the different platforms!

## Contents ##
* [**Prerequisites**](#setting-up-android_home) 
 * [Generating **Hello World!** project] (#generating-project)
 * [Updating project data] (#updating-project-data)
* [**Running**](#running-the-project)
 * [Running on Desktop] (#running-the-desktop-project)
 * [Running on Android] (#running-the-android-project)
 * [Running on iOS] (#running-the-ios-project)
* [**Packaging**](#packaging-the-project) 
 * [Packaging Desktop](#packaging-for-the-desktop)
 * [Packaging Android](#packaging-for-android)
 * [Packaging iOS](#packaging-for-ios)
* [**Debugging/Problems**](#debugging-and-common-problems) 
 * [Gradle tasks failing] (#gradle-tasks-are-failing)
 * [Common problems] (#common-problems)

## Prerequisites

### Generating project
`java -jar non.jar gen:hello`

This task will generate "Hello World!" project to `project/` folder. It will generate it for both JavaScript and Lua, so simply edit `non.cfg` to switch between them.

### Updating project data
`java -jar non.jar update`

Before you can package or run your project, you need to rebuild game data from `project/` folder. This small task will distribute them to correct folder across different platforms.

## Running the project ##
Gradle let's you easily run a project from the commandline. Just use the gradlew command specify your target platform and the run command for that platform.

[**Desktop**](#running-the-desktop-project) - [**Android**](#running-the-android-project) - [**iOS**](#running-the-ios-project)

### Running the desktop project ###
`java -jar non.jar desktop:run`

This compiles your core and desktop project, and runs the desktop starter. The working directory is the android project's assets folder!

### Running the Android project ###
`java -jar non.jar android:installDebug android:run`

This task will create a debug APK of your application, install it on the first connected emulator or device and start the main activity. The process is split into two tasks because the Android Gradle plugin lets you create multiple flavors of your app (e.g. debug as above, release, ...). You can find more information on the [Android Gradle Plugin site](http://tools.android.com/tech-docs/new-build-system/user-guide).

### Running the iOS project ###
`java -jar non.jar ios:run`

This command will launch your app on an iPhone simulator. Note that the first time you run your iOS project, the compilation will take a long time. Compilation time will decrease significantly on subsequent runs!

## Packaging the project ##
Every platform has a different kind of distribution format. In this section we'll see how we can generate those distributions via Gradle.

[**Desktop**](#packaging-for-the-desktop) - [**Android**](#packaging-for-android) - [**iOS**](#packaging-for-ios)

### Packaging for the desktop ###
`java -jar non.jar desktop:dist`

This will create a runnable JAR file located in the `dist/desktop/` folder. It contains all necessary code as well as all your art assets from the android/assets folder and can be run either by double clicking or on the command line via `java -jar jar-file-name.jar`. Your audience must have a JVM installed for this to work. The JAR will work on Windows, Linux and Mac OS X!

### Packaging for Android ###
`java -jar non.jar android:dist`

This will create an unsigned APK file in the `dist/android/` folder. You can install this APK file on any Android device that allows [installation from unknown sources](http://developer.android.com/distribute/open.html#unknown-sources). For distribution on the Google Play Store you have to [sign your APK](http://developer.android.com/tools/publishing/app-signing.html). The APK build by the above command is already in release mode, you you only need to follow the steps for keytool and jarsigner. 

### Packaging for iOS ###
`java -jar non.jar ios:dist`

This will create an IPA in the `dist/ios/` folder that you distribute to the Apple App Store. You can follow Apple's guide on [app store distribution](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/Introduction/Introduction.html)

## Debugging and common problems ##

### Gradle tasks are failing ###

If when you invoke gradle, the build or refresh fails to get more information, run the same command again and add the --debug arguments to the command.
e.g
```java -jar non.jar tasks --debug```
This will provide you with a stacktrace and give you a better idea of why gradle is failing.

### Common problems ###

(Confirmed) AVG - When running gradlew desktop:dist antivirus will cause this to fail. Add an exception to your antivirus to allow access.