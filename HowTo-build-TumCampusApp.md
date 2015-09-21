# Building TumCampusApp

## Step 1: Clone the repository

Execute the following commands to download the TumCampusApp repository:
	
	git clone https://github.com/TCA-Team/TumCampusApp.git --depth 1
	

>You can also download the whole history of this project by omitting the "--depth 1" option, but git then downloads ~120MB instead of ~6MB of data
	
## Step 2: Set up the Android SDK
In order to be able to build the app, you should download the following SDK components:
  
- [Android SDK tools](https://developer.android.com/tools/sdk/tools-notes.html), Android SDK platform-tools and [Android SDK Build-tools](https://developer.android.com/tools/revisions/build-tools.html)
- The latest version of the [Android SDK platform](https://developer.android.com/tools/revisions/platforms.html)
- Android support repository
- Android support library
- Google Repository
- Google Play services

## Step 3: Set up build system

There are several different tools available for building TumCampusApp. You only have to choose one of them.

### Building in Android Studio (recommended)
- In the welcome screen of [Android Studio](https://developer.android.com/sdk/index.html), go to QuickStart -> Open an existing Android Studio project
- Select the root directoy of the TumCampusApp repository and click "OK".
- To enable Git integration, add a Git root, by selecting "Add Root" in the Android Studio popup

### Building on the command-line with gradle
- You can either use the version of gradle that is installed on your system or the wrapper script `gradlew` in the project's repository. It is recommended to use the wrapper script because it will always use a version of gradle that is compatible with the project setup and it will update itself automatically if necessary.
- If you use the version of gradle that is installed on your system, make sure to use the latest version of gradle.
- You may need to set ANDROID_HOME to point to your Android SDK before running Gradle
```
export ANDROID_HOME=/Users/username/development/android/sdk
gradle foo
```

- The wrapper script can be found in the project's root folder. On Windows, you should use `gradlew.bat`, on all other operating system you should `gradlew`. You can execute the usual gradle commands by replacing the `gradle` command with `./gradlew`. For example  

		gradle assembleDebug
becomes 

		./gradlew assembleDebug

- Gradle will download the project's dependencies automatically when building the project.

#### Useful commands for building with gradle

Build debug APK:

	gradle assembleDebug
	
Install debug APK on device:
	
	gradle installDebug			
	
Print a list of all available commands:
	
	gradle tasks
	
More commands can be found in the [Gradle Plugin User Guide](http://tools.android.com/tech-docs/new-build-system/user-guide)

### Building a release APK with gradle

- If you want the release APK to be signed by gradle automatically, you have to edit `gradle.properties` in the root of the project's directory.
- Add the following lines to the `gradle.properties` and replace the value to the right of the `=` with information about your keystore:

		releaseStoreFile=keystore
		releaseStorePassword=password
		releaseKeyAlias=alias
		releaseKeyPassword=password

Please do not commit this file.
		
#### Useful commands for building release versions with gradle

Build release APK:

	gradle assembleRelease
	
Install release APK on device:
	
	gradle installRelease
	