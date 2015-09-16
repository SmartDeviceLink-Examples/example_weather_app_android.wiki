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

