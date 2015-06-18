## Introduction

#### Recommendations
Even if it's possible to create the Android application via Gradle command line, we heavily recommends to use [Android Studio][1].

## Build the application

#### In Android Studio
Please follow the [[Prerequisites]] if you haven't Android Studio installed and configured.


First you need to configure the type in gradle.properties
* Open **gradle.properties** file
* Find **DEFAULT_PUBLISH** key and replace **debug** value by **release** (if necessary)

Next you need to change Build Variant Type
* Open Build Variants View
* Select **customRelease** for **activiti-app** project

* Wait the end of the automatic build
* Launch the application
* APK is available at **Root project folder\activiti-app\build\outputs\apk**
* Your application file is : **activiti-app-custom-release-X.X.X-SNAPSHOT.apk**

*NB: The application can be build on Debug Mode or Release Mode. In Debug you can replace all previous mentions of* ***release*** & ***customRelease*** by ***debug*** and ***customDebug***.

#### In command line
* Open a Command Prompt in root project folder
* Tap and execute **gradlew assembleCustomRelease -PDEFAULT_PUBLISH=release **
* Wait the end of the build
* Go to **Root project folder\activiti-app\build\outputs\apk**
* Your application file is : **activiti-app-custom-release-X.X.X-SNAPSHOT.apk**

####More informations
* [Building and Running from Android Studio](http://developer.android.com/tools/building/building-studio.html)
* [Building and Running from the Command Line](http://developer.android.com/tools/building/building-cmdline.html)


[1]: http://developer.android.com/tools/studio/index.html