# Overview

To run Chromium Telemetry test (which topcoat perf test is built upon) on Android, there are 3 Android binaries are required: host_forwarder, device_forwarder and md5sum. And because of this dependency, a setup for building Chromium Android is required. This wiki will walk you through all steps that are required to successfully running topcoat performance test on Android.

#Steps Overview
1. Setup a Ubuntu 64bit environment.
2. Setup Chromium to build for Android.
3. Compile/Build device_forwarder, host_forwarder and md5sum for Android.
4. Run topcoat performance test on Android.

## Setup Ubuntu 64bit environment
1. Go to Ubuntu's official website to download the latest Ubuntu 64bit iso. Please **note** that it has to be the 64bit version because Chromium only build Android on 64bit Linux. 32bit won't work (build/android/envsetup.sh would fail).
2. Install Ubuntu on either a physical or virtual machine. Since the final testing will be ran on the physical Android device, so VM is fine for this purpose. If you choose to use a VM, make sure you assign at least 40GB to your VM's hard disk.
3. Enable root login for the convenience in compiling the code. But please evaluate the security risk that this might bring to your project. If you decide to go with this, here is a good post of how to do it: http://www.techlw.com/2012/05/enable-login-as-root-in-ubuntu-12041110.html
4. Install dependencies for our task. In terminal, execute command:
```apt-get install git subversion g++ libgtk2.0-dev libnss3-dev libgconf2-dev libpci-dev libgcrypt11-dev libgnome-keyring-dev libudev-dev libcups2-dev curl android-tools-adb```
5. Now your Ubuntu is ready for setup the build.

##Setup Chromium to build for Android
1. Download latest chromium source tarball from here: http://chromium-browser-source.commondatastorage.googleapis.com/chromium_tarball.html
2. Extract the tarball. Please **note** after uncompressing, the chromium folder could take as much as 10GB on your hard drive. So pay attention to the space available on your hard drive before you start, especially when you are using a VM.
3. Go into the folder you got and move the chromium folder to your local root path. Like /chromium.
4. Download depot_tools to your root path: 
```git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git```
Then add it to your PATH: ```export PATH=$PATH:/depot_tools```
5. Download latest Java Runtime from Oracle. Extract it to your local root path then add it to PATH: ```export PATH=$PATH:/jdk7.x/bin```
Please **note** that it has to be the Oracle JRE. OpenJRE won't work.

##Compile/Build device_forwarder, host_forwarder and md5sum for Android
1. Step into /chromium/src in your terminal
2. Execute command: ```. build/android/envsetup.sh```
Please **note** ```./build/android/envsetup.sh``` won't work.
3. Execute command: ```android_gyp```
4. Execute command: ```ninja -C out/Release device_forwarder host_forwarder md5sum```
Please **note** ninja is located in the depot_tools folder, so make sure you have it in your PATH.
5. Now you should have device_forwarder, host_forwarder and md5sum compiled in ```/chromium/src/out/Release```.
You don't need to touch them. Chromium Telemetry framework knows they are in there and will use them automatically when runs on Android.
6. Connect your Android device to your machine (if you use VM, make sure the device is connected to the VM but not the physical machine). You can verify your device is properly connected by executing command: ```adb devices```. If your devices is shown, then it means it has been successfully connected to your Ubuntu.
7. Step into /chromium/src/tools/perf, execute command: ```./run_multipage_benchmarks --browser=list```, now you should be able to see the chrome browser installed on your Android devices (if any is installed). If this step succeed, then it means Chromium Telemetry can reach to the Chrome browser on your Android device. 
8. Currently, Chromium Telemetry test only works with the Android Chrome Beta browser. The standard one will give you error during test run. So make sure you download and install Chrome beta from Google Play on your device (you need to google for the link of Chrome beta because you won't find it directly in Google Play).
9. Now we are ready to run our topcoat test!

##Run topcoat perf test on Android
From this point, no difference as you run topcoat performance test on Win or Mac. So you can just follow the  general steps to run the test. Have fun!

#Few References
* Chromium Telemetry: http://www.chromium.org/developers/telemetry
* Chromium Android Build Instructions: https://code.google.com/p/chromium/wiki/AndroidBuildInstructions