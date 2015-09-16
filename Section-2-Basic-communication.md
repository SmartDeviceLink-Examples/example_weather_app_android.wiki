# Section 2: Basic communication

The following steps show how basic RPCs work. This includes the most important requests called `Show`, `Speak`, `Alert`, `AddCommand` and the most important notification, `OnHMIStatus`. 

## Step 1: Send a welcome message

The app can now connect to the head unit and handles the lock screen properly. Now the app should welcome the user. First, we need a method that sends a Show and a Speak RPC for the welcome message. Later in this tutorial we will call this method multiple times and we don't want to hear this welcome prompt all the time.

```java
// file SmartDeviceLink.java

private void showWelcomeMessage() {
 try {
	Show showRequest = new Show();
	showRequest.setMainField1(getResources().getString(R.string.welcome_textfield1));
	showRequest.setMainField2(getResources().getString(R.string.welcome_textfield2));
	showRequest.setMainField3(getResources().getString(R.string.welcome_textfield3));
	showRequest.setMainField4(getResources().getString(R.string.welcome_textfield4));
	showRequest.setAlignment(TextAlignment.CENTERED);
	showRequest.setCorrelationID(autoIncCorrId++);
	proxy.sendRPCRequest(showRequest);
	mWelcomeCorrId = autoIncCorrId++;
	proxy.speak((getResources().getString(R.string.welcome_speak)), mWelcomeCorrId);
	} catch (SyncException e) {
		Log.e(SmartDeviceLinkApplication.TAG, "Failed to perform welcome message", e);
	}
      }
}
```

Before we call this method and start sending a welcome message to the head unit we must ensure to identify when the app has been selected by the user via SmartDeviceLink. This can be done by using the `OnHMIStatus` notification. This notification informs the app about the current system context, the audio streaming state and about the HMI level on the head unit. When your app receives the HMI level FULL you know that the app is visible on the screen of the head unit. When receiving the HMI level FULL for the first time you know that the app was started by the user. To identify the first time notification add a Boolean property to the service class set to YES when receiving the first time the HMI level FULL and set to NO when setting up a proxy object.

```java
// file SmartDeviceLinkService.java

public void onOnHMIStatus(OnHMIStatus notification) {
		currentHMILevel = notification.getHmiLevel();
...
         switch (currentHMILevel) {
		  case HMI_FULL:
...
                       if (notification.getFirstRun()) {
...
			// Perform welcome
			showWelcomeMessage();
...
                       }
                   }
...
}


```


## Step 2: Show current weather conditions

The previous step was using a Show and Speak request in a very simple way. For a weather app it is very important to show the current weather conditions. To do this we will create a new method to show the weather conditions by using a Show and a Speak request. In case the app has not received any data we use the Alert request to show a text on the head unit explaining this.

```java
// file SmartDeviceLinkService.java

private void showWeatherConditions(boolean includeSpeak) {

...

}
```

First we will check if weather conditions exist. Then we directly start with finding out what units we need based on the user settings, how many textfields on the display are availabe to show the current weather conditions with temperature, the units, the percipatation, humidity and windspeed.

```java
 if (mWeatherConditions != null) {
...
    float temperature = mWeatherConditions.temperature;
    float windSpeed = mWeatherConditions.windSpeed;
    float precipitation = mWeatherConditions.precipitation;
    float humidity = mWeatherConditions.humidity;
    String title = mWeatherConditions.conditionTitle;

...
    if (!unitsInMetric) {
        temperature = UnitConverter.convertTemperatureToImperial(temperature);
        windSpeed = UnitConverter.convertSpeedToImperial(windSpeed);
        precipitation = UnitConverter.convertLengthToImperial(precipitation);
    }

...

    String field1 = "";
    String field2 = "";
    String field3 = "";
    String field4 = "";
    String mediatrack = String.valueOf((int)precipitation) + "%" ;
    if (mNumberOfTextFields < 2) {
        field1 = String.format(Locale.getDefault(), "%s",abbreviate(title)) + 
		String.format(Locale.getDefault(), "%.0f %s",	temperature, tempUnitsShort);
    } 
    else if (mNumberOfTextFields < 3) {
	field1 = String.format(Locale.getDefault(), "%s", title);
        if (mDisplayType == DisplayType.CID || mDisplayType == DisplayType.NGN) {
	    field2 = String.format(Locale.getDefault(), "%.0f %s", temperature, tempUnitsShort);			
        } else {
            field2 = String.format(Locale.getDefault(), "%.0f\u00B0%s", temperature, tempUnitsShort);
        }
    } 
    else {
	field1 = String.format(Locale.getDefault(), "%s", locationString);
	field2 = String.format(Locale.getDefault(), "%s", title);
	field3 = String.format(Locale.getDefault(),	"%.0f\u00B0%s, %.0f%%, %.0f %s", temperature,  
                 tempUnitsShort, humidity, windSpeed, speedUnitsShort);
	}

...

```

Now we can start to create the `Show` request At the end we just send this show request to the head unit.

```java
...

    showRequest = new Show();
    showRequest.setMainField1(field1);
    showRequest.setMainField2(field2);
    showRequest.setMainField3(field3);
    showRequest.setMainField4(field4);
    showRequest.setMediaTrack(mediatrack);
    showRequest.setAlignment(TextAlignment.LEFT_ALIGNED);

...

    proxy.sendRPCRequest(showRequest);

```

We should also use the `Speak` request to make use of the voice engine. This will give out the current weather conditions in a full sentence via the audio system of the vehicle using the TTS engine.

```java
  if (includeSpeak) {
      String speakString;
      Vector<TTSChunk> chunks = new Vector<TTSChunk>();
      TTSChunk chunk = new TTSChunk();
      if (temperature <= -1) {
	 speakString = String.format(Locale.getDefault(), 							     
                 getResources().getString(R.string.weather_conditions_neg_temp_speak),
                 title, temperature * -1, humidity, windSpeed, speedUnitsFull, lengthUnitsFull);
      } else {
	  speakString = String.format(Locale.getDefault(),
                  getResources().getString(R.string.weather_conditions_speak),
                  title, temperature, humidity, windSpeed, speedUnitsFull, lengthUnitsFull);
      }
      chunk.setText(speakString);
      chunk.setType(SpeechCapabilities.TEXT);
      chunks.add(chunk);
      Speak speakRequest = new Speak();
      speakRequest.setTtsChunks(chunks);
      speakRequest.setCorrelationID(autoIncCorrId++);
      proxy.sendRPCRequest(speakRequest);
  } 
```

At the end in case weather conditions do not exist we updating the HMI with a speak and corresponding text information is done with the method showNoConditionsAvail.

```java
...
  else {
    showNoConditionsAvail();	
  }
...
```

Done. The method can now show and read out the current weather conditions. We don't have any place to call the method right now. The next step will provide a voice command to perform this operation.


## Step 3: Use commands
Commands are the most important way to give the user the option to control the app through the head unit. Commands can be either offered on the head unit inside the in-app menu for manual interaction and/or made accessible through the voice recognition engine as a voice command so that he user may control the app through his voice. Interacting with the app via voice commands can be initiated by the user by pressing the push-to-talk button.

In this step, MobileWeather will provide a command to show the current weather conditions. This command will be added right after the welcome message has been sent and shall be made available as voice and in-app menue command.

```java

public void onOnHMIStatus(OnHMIStatus notification) {
...
    case HMI_FULL:
    ...
     // Perform welcome
     showWelcomeMessage();
     // Add commands
     addCommands();
     ...
}

private void addCommands() {
    Vector<String> vrCommands = null;
    try {
         vrCommands = new Vector<String>(Arrays.asList(getResources().getString(R.string.vr_current),
                                         getResources().getString(R.string.vr_current_cond)));
         proxy.addCommand(VIEW_CURRENT_CONDITIONS, getResources().getString(R.string.cmd_current_cond),
                          vrCommands, autoIncCorrId++);

    ...
    }

```

The example above shows the request to add the voice command for "current conditions" and also the menu parameter that are used to list the command in the in-app menu. Now user may activate the command by selecting it from the in-app menue or alternatively, when the user presses the PTT button he can say "show current conditions". In that case the head unit will detect the voice command and return this as a notification to the app by using the specified command ID.

```java
// file SmartDeviceLinkService.java

public void onOnCommand(OnCommand notification) {
    ...
    switch (command) {
    case VIEW_CURRENT_CONDITIONS:
        mActiveInfoType = InfoType.WEATHER_CONDITIONS;
        break;
    ...
}
```


## Step 4: Use hard buttons

Hard buttons are buttons that are available on the control panel on the head unit. An app can subscribe to these buttons so they receive notifications when the user presses these buttons. An app can only subscribe to named buttons like OK, the preset buttons (0-9) or seek left and right in case of a media app. We will demonstrate how to subscribe to the PRESET_1 button and we will repeat the call of the weather conditions.

In the following we create a method to subscribe to the button.


```java
// file SmartDeviceLinkService.java
private void subscribeButtons() {
    try {
         proxy.subscribeButton(ButtonName.PRESET_1, autoIncCorrId++);		
    } catch (SyncException e) {
	e.printStackTrace();
	Log.e(SmartDeviceLinkApplication.TAG, "Failed to subscribe to button \"PRESET_1\"", e);
    }
}
```

This is it already. Call this method on app startup on the head unit.

```java
// file SmartDeviceLinkService.java

public void onOnHMIStatus(OnHMIStatus notification) {
	currentHMILevel = notification.getHmiLevel();
...
         switch (currentHMILevel) {
		  case HMI_FULL:
...
                       if (notification.getFirstRun()) {
...
			// Perform welcome
			showWelcomeMessage();

                        // Add commands
			addCommands();
				
			// Subscribe buttons
			subscribeButtons();
...
                       }
                   }
...
}
```
Now every time the user presses this button your app receives an `OnButtonPress` notification but currently nothing will happen. We must detect inside this notification that this button was pressed and call the repeat method.

```java
// file SmartDeviceLinkService.java
public void onOnButtonPress(OnButtonPress notification) {
	        ...
                switch (notification.getButtonName()) {
                case CUSTOM_BUTTON:		     
                ...
		case PRESET_1:
		    updateHmi(true);
		    break;
                 ...
  }
}
```
It's done. Now the current weather conditions will be repeated when this button is pressed.


## Step 5: Use soft buttons

Soft buttons are a very good way to provide key features of the app accessible very fast in your app. Soft buttons can be added to a Show request to be shown usually at the bottom of the screen. Alerts support soft buttons, too. This way you can show a popup to the user to make a specific decision on a short question. This step will add a soft button to the screen to make it easy to show the current weather conditions.

```java
// file SmartDeviceLinkService.java

private static final int SHOW_CONDITIONS_ID = 101;

public void onCreate() {
    ...
    mShowConditions = new SoftButton();
    mShowConditions.setSoftButtonID(SHOW_CONDITIONS_ID);
    mShowConditions.setText(getResources().getString(R.string.sb1));
    mShowConditions.setType(SoftButtonType.SBT_TEXT);
    mShowConditions.setIsHighlighted(false);
    mShowConditions.setSystemAction(SystemAction.DEFAULT_ACTION);
    ...
}

```
To react on a button press your app receives an `OnButtonPress` notification. The handler will determine the kind of information update, in this case to show the current weather condition. showWeatherConditions is then triggered via  the method updateHmi.

First we need to check out if a soft button (custom button) was pressed. Then we fetch the button id and try to find out what command to perform. If the button for current conditions was pressed we send the weather conditions to the head unit.

```java
// file SmartDeviceLinkService.java
	public void onOnButtonPress(OnButtonPress notification) {
		...		
		switch (notification.getButtonName()) {
		case CUSTOM_BUTTON:
			switch (notification.getCustomButtonName()) {
			case SHOW_CONDITIONS_ID:
				mActiveInfoType = InfoType.WEATHER_CONDITIONS;
				break;
                        }
                ...
                }
                ...
                updateHmi(true);
         }


	private void updateHmi(boolean includeSpeaks) {
		switch (mActiveInfoType) {
		case WEATHER_CONDITIONS:
			showWeatherConditions(includeSpeaks);
			break;
                 ...
                }

```
I the method showWeatherConditions a vector of soft buttons is created to be used in the `Show` request.
As the availabilty of soft buttons depends on the display type in the head unit, it is neccessary to check whether it makes sense to add soft buttons to the `Show` request. 
```
private void showWeatherConditions(boolean includeSpeak) {
                   ...
                   if (mDisplayType != DisplayType.CID && mDisplayType != DisplayType.NGN) {
                       Vector<SoftButton> softButtons = new Vector<SoftButton>();
                       softButtons.add(mShowConditions);
                       softButtons.add(mShowExtendedForecast);
                       softButtons.add(mShowHourlyForecast);
                       Log.d(SmartDeviceLinkApplication.TAG, "Sending soft buttons");
                       showRequest.setSoftButtons(softButtons);
                      }
                   ...
                   proxy.sendRPCRequest(showRequest);
                   ...
                   }
```

## Step 6: Set global properties

At any time the user can say "help" to get needed information to work with your app. This also applies when the user says nothing. This is solved by providing help prompts and timeout prompts. These two prompts are used when the user presses the push-to-talk (PTT) button. The user will then get access to the apps help menu that an app can modify by using the RPC called SetGlobalProperties.

In most cases it is sufficient to prompt the list of voice commands and give guidance what the most important commands do. Additionally you can list the most important voice commands on the head unit.

```java
// file SmartDeviceLinkService.java
public void onOnHMIStatus(OnHMIStatus notification) {
    ...
    switch (currentHMILevel) {
		case HMI_FULL:
                ...
                // Custom help and timeout messages
		try {
		     proxy.setGlobalProperties((getResources().getString(R.string.gp_help_prompt)), 
                                               (getResources().getString(R.string.gp_timeout_prompt)),
                                                autoIncCorrId++);
		     } catch (SyncException e) {
                         Log.e(SmartDeviceLinkApplication.TAG, "Failed to setup global properties", e);
                     } 
                 ...
     }
}

```

The head unit will use this information to prepare a help prompt, a timeout prompt and a list of VR help items.
