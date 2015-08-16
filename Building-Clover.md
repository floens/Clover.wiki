## Building Clover

### Install the required tools
* Install [git](http://git-scm.com/downloads)  
* Install the latest [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (NOT just the jre)  
* Install [Android Studio](https://developer.android.com/sdk/installing/studio.html)  


### Fork and clone
* Fork Clover by pressing the Fork button  
* Open up a terminal (git bash if on Windows)  
* Clone your new repo `git clone https://github.com/YOURNAME/Clover`  


### Setup Android Studio
* Open Android Studio  
* Click "Import Project..."  
* Select the file `Clover/Clover/build.gradle` and press OK  
* Wait for Gradle to be finished (accept any Windows firewall alerts in the background if on Windows)  
* Click the SDK Manager button at the top  
* Open up the [build.gradle file](https://github.com/Floens/Clover/blob/dev/Clover/app/build.gradle)  
* In the SDK Manager enable the checkbox on the Android version with the same API level as the `compileSdkVersion` in build.gradle  
* Also enable the checkbox on the Android SDK Build-tools with the same version as the `buildToolsVersion` in build.gradle  
* Click the "Install packages..." button  
* Close the SDK Manager when finished  
* Open up the Clover/build.gradle file in Android Studio  
* Click "try again" to sync the project  
* Wait for Gradle to finish (can take a very long time)   
And you're ready to make changes!


### Create a pull request
* Commit your changes `git commit -a` `i`, enter a descriptive message and save with `ESC` `:wq` `ENTER`  
* Push your changes to your repo `git push`  
* Make a pull request at [https://github.com/YOURNAME/Clover/pulls](https://github.com/YOURNAME/Clover/pulls)  
* Make a descriptive title and click Create pull request button


### Compiling Clover for first-timers
* In Android Studio, make sure the module tab at the top is set on "app"
* Click the Run button next to the app module selection tab
* If an Android Virtual Device tab pops up and you are not sending the compiled app to a connected device OR testing the app in a VM, click "Cancel" in the window.
* The compiled app should be generated in the folder Clover/Clover/generated/apk/
* The generated .apk file to be installed on a device will be named app-debug.apk if compiling straight from github.
