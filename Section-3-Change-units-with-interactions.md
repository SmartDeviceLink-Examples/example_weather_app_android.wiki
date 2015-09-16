# Section 3: Change units with interactions

When an app considers a use case that wants to give the user the opportunity to do a selection out of a set of choices, this can be implemented by using the "PerformInteraction" mechanism. 

The single choices are taken together in a "ChoiceSet" with a unique ID. "PerformInteraction" will present the available choices by referring to the "ChoiceSet" via this ID. 
Each choice of a set also needs a unique ID that will be sent to the app when the user made a choice.

The MobileWeather app wants to allow the user to choose the units of the temperature to be either metric or imperial. We will use an interaction choice set for that purpose.
To achieve that the three steps listed below and explained in the following are required:

* Step 1: Create interaction choice set
* Step 2: Perform interaction request
* Step 3: Handle interaction response

## Step 1: Create interaction choice set

First we need to create an interaction choice set to select the unit of the temperature. We can select metric or imperial. These two choices will be the elements of the choice set. As already mentioned we need unique Ids for the choices and the choice set. Similar to voice commands we will define integer numbers for this. We also need to write a method that creates this choice set.

```java
// file SmartDeviceLinkService.java

private static final int CHANGE_UNITS_CHOICESET = 1;
private static final int METRIC_CHOICE = 1;
private static final int IMPERIAL_CHOICE = 2;
...
private void createChangeUnitsInteractionChoiceSet() {
	Choice metricChoice = null;
	try {
		metricChoice = new Choice();
		metricChoice.setChoiceID(METRIC_CHOICE);
		metricChoice.setMenuName(getResources().getString(R.string.choice_metric_menue));
		metricChoice.setVrCommands(new Vector<String (Arrays.asList(getResources().getString(R.string.choice_metric_vr))));
		Choice imperialChoice = new Choice();
		imperialChoice.setChoiceID(IMPERIAL_CHOICE);
		imperialChoice.setMenuName(getResources().getString(R.string.choice_imperial_menue));
		imperialChoice.setVrCommands(new Vector<String>(Arrays.asList(getResources().getString(R.string.choice_imperial_vr))));
		proxy.createInteractionChoiceSet(new Vector<Choice>(Arrays.asList(metricChoice,	imperialChoice)), CHANGE_UNITS_CHOICESET, autoIncCorrId++);
		} catch (SyncException e) {
		e.printStackTrace();
		Log.e(SmartDeviceLinkApplication.TAG, "Failed to create IntereactionChoiceSet for changing units", e);
	}
}
```
The most important parameter of this request is the choice set array. The Choice class provides the significant data for the head unit. Each choice will get a unique id and will be set to the name of the unit type. The parameter to set VR commands is an array that can hold multiple VR synonyms for this choice. This makes things easier if multiple, voice related options apply to one choice. 

Now we need to call this method when the app gets connected via SmartDeviceLink so that the choiceset is available on the headunit.


```java
// file SmartDeviceLink.java

public void onOnHMIStatus(OnHMIStatus notification) {
...
     // Perform welcome
     showWelcomeMessage();

     // Add commands
     addCommands();
			
     // Create InteractionChoicedSet for changing units
     createChangeUnitsInteractionChoiceSet();

     // Subscribe buttons
     subscribeButtons();
...
}
```


In order to let the user change the unit of the temperature, a command needs to be added that triggers the PerformInteraction procedure and present the choices to the user. In the following it is shown how the command is build so that it may be manually selected or via voice.

```java
// file SmartDeviceLinkService.java

private static final int CHANGE_UNITS = 4;
...
private void addCommands() {
	Vector<String> vrCommands = null;
	try {
             
             ...
			
	     vrCommands = new Vector<String>(Arrays.asList(getResources().getString(R.string.vr_change_units), 
				getResources().getString(R.string.vr_units)));
	     proxy.addCommand(CHANGE_UNITS, getResources().getString(R.string.cmd_change_units), vrCommands, autoIncCorrId++);
		
             ...
		
		} catch (SyncException e) {
			e.printStackTrace();
			Log.e(SmartDeviceLinkApplication.TAG, "Failed to add commands", e);
		}
	}
```	

## Step 2: Perform interaction request

In the previous step, we have added a method to create an interaction choice set and a command that triggers the PerformInteraction procedure.

When the user performs the command "Change Units", either manually or voice activated, the handler `OnCommand` is called to react on this command. Here the request for PerformInteraction is sent.

```java
// file SmartDeviceLinkService.java
public void onOnCommand(OnCommand notification) {
...
case CHANGE_UNITS:
...
proxy.performInteraction(getResources().getString(R.string.interaction_units_prompt), //initPrompt
       getResources().getString(R.string.interaction_units_displaytext),//displayText					 
       CHANGE_UNITS_CHOICESET,//interactionChoiceSetID
       getResources().getString(R.string.interaction_units_help_prompt), //helpPrompt
       getResources().getString(R.string.interaction_units_timeout_prompt), //timeoutPrompt
       InteractionMode.BOTH, //interactionMode
       100000, //timeout
       autoIncCorrId++);//correlationID					

```

This method will send a request to perform the interaction. Interactions can be performed in different modes. The interaction modes are:

* **VR_ONLY** to perform an interaction only in voice mode. The user will be able to select a choice by speaking out the choice.
* **MANUAL_ONLY** to perform an interaction only in manual mode. The user will be able to scroll 
* **BOTH** to perform an interaction first in voice mode and if this fails in manual mode. 

The interaction mode can be set using the parameter. 

The next step will cover how to handle the decision of the user.

## Step 3: Handle interaction response

The app is now capable of performing an interaction to change the units. Let's now work with the user decision of this interaction. To do this we have to listen to the response of the `PerformInteraction` request.

```java
// file SmartDeviceLinkService.java

public void onPerformInteractionResponse(PerformInteractionResponse response) {
...
}
```
Interactions are common to be aborted by the user or rejected by the head unit. For this reason the first code we put in is to check the result code of the response. Only a successful response will tell us the ID of the selected choice. We need to get the ID and check if it is one of the choices to change the units.

```java
...
  if (response.getSuccess()) {
			Integer choiceID = response.getChoiceID();
			switch (choiceID) {
			        case METRIC_CHOICE:
				     setUnitsMetric();
				     break;
			        case IMPERIAL_CHOICE:
				     setUnitsImp();
				     break;
...
```

In case the user selected a unit the further processing of the needed information to update the HMI is done by the respective methods.

