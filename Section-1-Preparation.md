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

## Step 2: Create SmartDeviceLinkReceiver class

The class implements a BroadcastReceiver which listend to intents related to Bluetooth connections. Depending on whether a Bluetooth ACL connection has been establishe or terminated the start or stop of the  SmartDeviceLinkService will be initiated.

```java
// file SmartDeviceLinkReceiver.java
public class SmartDeviceLinkReceiver extends BroadcastReceiver {	
	public void onReceive(Context context, Intent intent) {
		// Start the SmartDeviceLinkService on BT connection
		if (intent.getAction().compareTo(BluetoothDevice.ACTION_ACL_CONNECTED) == 0) {
			Log.i(SmartDeviceLinkApplication.TAG, "ACL Connect");
			SmartDeviceLinkApplication app = SmartDeviceLinkApplication.getInstance();
			if (app != null) {
				Log.i(SmartDeviceLinkApplication.TAG, "Starting services");
				app.startSdlProxyService();
				app.startServices();
			}
		}
		// Stop the SmartDeviceService on BT disconnection
		else if (intent.getAction().compareTo(BluetoothDevice.ACTION_ACL_DISCONNECTED) == 0) {
			Log.i(SmartDeviceLinkApplication.TAG, "ACL Disconnect");
			SmartDeviceLinkApplication app = SmartDeviceLinkApplication.getInstance();
			if (app != null) {
				SmartDeviceLinkService als = SmartDeviceLinkService.getInstance();
				if (als != null) {
					Log.i(SmartDeviceLinkApplication.TAG, "Stopping als");
					app.endSdlProxyService();
				}
		    	if (SmartDeviceLinkApplication.getCurrentActivity() == null) {
		    		app.stopServices();
		    	}
			}
		}
	}
}
```
The methods `startSdlProxyService` and `endSdlProxyService` are implemented in the class `SmartDeviceLinkApplication`, which we will create in the next step.



## Step 3: Create SmartDeviceLinkApplication class
The implementation of the aforementioned methods are shown in the following. They will be used to start or stop the   SmartDeviceLinkService which creates finally the proxy we need to communicate with the head unit.

```java
// file SmartDeviceLinkAppLication.java
public class SmartDeviceLinkApplication extends Application {
...
    public void startSdlProxyService() {
       	Log.i(SmartDeviceLinkApplication.TAG, "Starting SmartDeviceLink service");
        // Get the local Bluetooth adapter
        BluetoothAdapter mBtAdapter = BluetoothAdapter.getDefaultAdapter();

        // If BT adapter exists, is enabled, and there are paired devices, start service/proxy
        if (mBtAdapter != null)
		{
			if ((mBtAdapter.isEnabled() && mBtAdapter.getBondedDevices().isEmpty() == false)) 
			{
	        	Intent startIntent = new Intent(this, SmartDeviceLinkService.class);
	        	startService(startIntent);
			}
		}
	}
...
    // Stop the SmartDeviceLinkService
    public void endSdlProxyService() {
        Log.i(SmartDeviceLinkApplication.TAG, "Ending SmartDeviceLink service");
        SmartDeviceLinkService serviceInstance = SmartDeviceLinkService.getInstance();
        if (serviceInstance != null){
            serviceInstance.stopService();
        }
    }
...

public void startWeatherUpdates() {
    	Log.i(SmartDeviceLinkApplication.TAG, "Starting weather updates");
    	mWeatherAlarm.startPendingLocation();
    }
    
    public void endWeatherUpdates() {
    	Log.i(SmartDeviceLinkApplication.TAG, "Stopping weather updates");
    	mWeatherAlarm.stop();
    }
    
    public void startLocationServices() {
    	Log.i(SmartDeviceLinkApplication.TAG, "Starting location service");
    	if (mLocationServices != null) {
    		mLocationServices.start();
    	}
    }

    public void endLocationServices() {
    	Log.i(SmartDeviceLinkApplication.TAG, "Stopping location service");
    	if (mLocationServices != null) {
    		mLocationServices.stop();
    	}
    }
    
    public void startServices() {
    	startSdlProxyService();
        startLocationServices();
        startWeatherUpdates();
    }
    
    public void stopServices() {
    	boolean noUIActivity;
    	boolean noApplinkService;
    	
    	noUIActivity = (currentUIActivity == null);
    	noApplinkService = (SmartDeviceLinkService.getInstance() == null);
    	
    	Log.d(TAG, "Attempting to stop services");
		if(noUIActivity && noApplinkService){
			Log.d(TAG, "Stopping services");
			endWeatherUpdates();
    		endLocationServices();
    		return;		
    	}
    	Log.d(TAG, "Not stopping services");
    }

```
As can be seen the class implements also the methods for starting and stopping services we need for the actual weather forecast, such as weather updates and location services.

## Step 4: Create SmartDeviceLinkService class

The communication between your app and the vehicle works asynchronously using RPCs (remote procedure calls). Your app sends requests and receives responses to fetch information or to manipulate the behavior of the vehicles head unit. In addition to requests and responses, your app will receive notifications when the driver has triggered a specific event, e.g. a button press or a change in vehicle status.

The SmartDeviceLinkService implements IProxyListenerALM and contains all the methods used to forward the responses and notifications to your app. The class `SdlProxyALM` will handle the communication and provide methods to send requests to the head unit. Your app must not have multiple instances of the proxy and handle the lifecycle of the proxy object. 

In the following some some handler for typical notifications sent from the head unit are shown together with the methods to start and  terminate the proxy, which will be explained in more detail later.

```java
// file SmartDeviceLinkService.java
public class SmartDeviceLinkService extends Service implements IProxyListenerALM {
...
    public void startProxy()
...
    public void disposeProxy()
...
    public void onOnHMIStatus()
...
    public void onOnCommand(OnCommand notification) 
...
    public void onOnButtonPress(OnButtonPress notification) 
...
    public void onOnLockScreenNotification(OnLockScreenStatus notification) 
...
    public void onAddCommandResponse(AddCommandResponse response) 
...
}
```



### Proxy lifecycle

When the service is started, it must create and setup a proxy object. The method startProxy creates the proxy and sets it up to work with the head unit. There are some parameters to be considered. For instance the handover of the string "MobileWeather" will be used as voice command to start the app and the app can be also found with this name under the mobile apps menu. Furtheron we declare MobileWeather as a non-media app by setting the Boolean field to "false". We can also specify the language the app wants to use for user interactions on the display ("mDesiredAppHmiLanguage") and which language is desired for voice ("mDesiredAppSdlLanguage") related user interactions (TTS and VR). Each app needs to provide its app id by which it will be recognized by the head unit and determined whether the app is eligible to connect to head unit and what permissions are granted to the app. To obtain an app id please contact the connectivity team of your desired vehicle manufacturer. For Ford SYNC please get in contact by visiting https://developer.ford.com/. The last paramter specifies the transport media used for the communication between the app resp. the phone and the head unit. Here we consider a Bluetooth connectiion to be used which is the standard  transport media for Android phones communicationg via SDL with a head unit.
This code shows how to create the proxy:

```java
// file SmartDeviceLinkService.java
...
public void startProxy() {
    if (proxy == null) {
        try {
            BaseTransportConfig transport = new BTTransportConfig();
            proxy = new SdlProxyALM(this, "MobileWeather", false, mDesiredAppSdlLanguage, mDesiredAppHmiLanguage,
                                    "330533107", transport);
            mRegisteredAppSdlLanguage = mDesiredAppSdlLanguage;
            mRegisteredAppHmiLanguage = mDesiredAppHmiLanguage;				
        } catch (SdlException e) {
            e.printStackTrace();
            // error creating proxy, returned proxy = null
            if (proxy == null) {
                stopSelf();
            }
        }
    }
}
...

```


A proxy object can only be used once for each connection to the head unit. When your phone gets disconnected from the head unit, you need to dispose the old proxy. A lockscreen is also to be cleared if existing. This code shows how to dispose the proxy:

```java
// file SmartDeviceLinkService.java
public void disposeSyncProxy() {
...
    if (proxy != null) {
        try {
            proxy.dispose();
        } catch (SdlException e) {
            e.printStackTrace();
        }
        proxy = null;
        LockScreenManager.clearLockScreen();
    }
}
...
```

These two methods start or dispose the proxy. We should now call these methods in the right places. The proxy needs to be created when the method “onStartCommand” is called and destroyed when “ shutdown” is called. Below you will see the methods to handle the proxy lifecycle:

```java
@Override
public int onStartCommand(Intent intent, int flags, int startId) {
    ...		
    if (intent != null) {
        mBtAdapter = BluetoothAdapter.getDefaultAdapter();
        if (mBtAdapter != null) {
            if (mBtAdapter.isEnabled()) {
                startProxy();
            }
         }
    }
}


private void shutdown() {
   ...
   disposeSyncProxy();
   LockScreenManager.clearLockScreen();
   ...
}

```
## Step 5: Manage lock screen requirements

This step will focus on the lock screen implementation, which is required for all SmartDeviceLink enabled apps.

A lock screen is required on the mobile device whenever your application is connected to and running on the head unit. The lock screen will remove the ability for the user to interact with the app on the phone. Instead, the user should use the voice commands and control elements of the vehicle head unit.  More details can be found in the “Lock screen” section of the developer guide or under https://developer.ford.com/pages/develop.

### Lock screen activity

We must now create an activity that will replace the view of your app. For MobileWeather this activity is provided by the class `LockScreenActivity.java` . The lockscreen shall display the current location along with the Ford logo,  the name of the app and its icon, which is a cloud. The layout is specified in `lockscreen.xml`.

### Lock screen management

We introduce a class for managing the lockscreen. The class in MobileWeather is called `LockScreenManager.java`. The class will provide the methods for bringing up `showLockScreen` or clearing `clearLockScreen`the lockscreen. In addtion a method will be introduced that serves for querying the current status of the lockscreen `getLockScreenStatus`.

```java
// file LockScreenManager.java

public class LockScreenManager {
	// variable to contain the current state of the lockscreen
	private static boolean lockScreenUp = false;
        public static synchronized void showLockScreen() {
            Activity currentAct = SmartDeviceLinkApplication.getCurrentActivity();
            if (currentAct != null && !currentAct.getClass().equals(LockScreenActivity.class)) {
                if (((SmartDeviceLinkActivity) SmartDeviceLinkApplication.getCurrentActivity()).isActivityonTop() == true) {
                    Intent i = new Intent(SmartDeviceLinkApplication.getInstance(), LockScreenActivity.class);
                    i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                    i.addFlags(Intent.FLAG_ACTIVITY_NO_USER_ACTION);
                    SmartDeviceLinkApplication.getInstance().startActivity(i);
                }
            }
            lockScreenUp = true;		
	}

 public static synchronized void clearLockScreen() {
     if (LockScreenActivity.getInstance() != null) {  
         LockScreenActivity.getInstance().exit();
     }
     lockScreenUp = false;
 }
	
 public static synchronized boolean getLockScreenStatus() {
     return lockScreenUp;
 }	
}

```


### Lock screen notification

We now have methods to manage the lock screen by using notifications. We post these when the head unit sends lock screen notifications. In the OnLockScreenStatus notification, add the following code:

```java
// file SmartDeviceLinkService.java
@Override
public void onOnLockScreenNotification(OnLockScreenStatus notification) {
    Log.i(SmartDeviceLinkApplication.TAG, "OnLockScreenStatus: " + notification.getShowLockScreen().toString());
    LockScreenStatus status = notification.getShowLockScreen();
    if (status == LockScreenStatus.OPTIONAL || status == LockScreenStatus.REQUIRED) {
        LockScreenManager.showLockScreen();
    } 
    else {
        LockScreenManager.clearLockScreen();
    }
}
```

When the head unit tells the app to manage the lock screen, this code posts the lock screen notifications. The lock screen can have the following cases/states:

* **REQUIRED:** The lock screen is required in certain circumstances, e.g. when the app is started on the head unit and the vehicle is in motion. The user must not use the phone to control your app when the vehicle is in motion. For this reason, the lock screen is required in this case.
* **OPTIONAL:** The lock screen can be visible (but is not required) when the app is started and the vehicle is not in motion. In some cases, it can be helpful for the app to avoid having both the phone UI and the head unit view available to the user, e.g. showing a playlist on the head unit while editing it on the phone at the same time.
* **OFF:** The lock screen must be removed when the phone is disconnected or the app is no longer available on the head unit. The user can close the app on the head unit or turn off the vehicle.



