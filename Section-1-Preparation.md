# Section 1: Preparation

The following steps will show you how to integrate the SmartDeviceLink SDK with your app, including the project configuration and the code needed to register your app with the head unit. These steps are mandatory for all apps.


## Step 1: Integrate SmartDeviceLink SDK

In order for your app to communicate with the vehicle you need to add the SmartDeviceLink SDK to your project.
The SmartDeviceLink SDK is available on GitHub. You can download the project or clone the repository from https://github.com/smartdevicelink/sdl_android. You may build the library manually and add it to your MobileWeather project or add a reference to it.  

Regardless whether you have a existing app which you want to enahnce with SmarSeviceLink capabilities or start a new app from scratch, in any case a set of classes needs to be available for the communcatoin with the head unit.

The following classes are needed:

* `SmartDeviceLinkReceiver` is a BroadcastReceiver which listens to intents informing whether a Bluetooth connection to a headunint has been established or terminated. Starting or stopping of the `SmartDeviceLinkService` will be initated base on these intents. Step 2 describes this class.
* `SmartDeviceLinkApplication` provides the implemention of the methods for starting and stopping the `SmartDeviceLinkService`. Step 3 describes this class.
* `SmartDeviceLinkService` creates the proxy. The application can comumnicate with the head uint via the proxy by sending request, receiving responses and litening to notifications coming from the head unit. Step 4 describes this class. Step 4 describes this class.
* `LockScreenActivity`will show a locked UI on the phone, which is required for saftey reasons. The lockscreen will prevent that the user can communicate with the app via the touch display of the phone. Step 5 describes this class.
