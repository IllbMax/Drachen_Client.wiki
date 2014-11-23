# Usage

## Installation
see [Installation](./Installation)

## Tips for Testing
You can use Fake GPS apps (eg. [Fake GPS](https://play.google.com/store/apps/details?id=com.lexa.fakegps)) to access quests at other locations.  
If you use the emulator in eclipse you can use the DDMS to set the location.

## Starting
As you start the app you should select the server to connect with. This can be done by clicking on the config button at the actionbar:  
The server is running currently at:  
>`http://vsisappsrv-lehre.informatik.uni-hamburg.de:8080/drachen3/`  
>(make sure you don't forget the last slash "_/_")

Now you can _login_ or _register_.


## Available Quests
Lists all quests you can start at your current location. If you enter a new location a new list of Quest will be shown. Start them by clicking at _Start_.  
The list contains the quest titles and can be extended to show you the description.

## On going Quests
Lists all started quests and shows their status. With a long click you can stop, finish the quests or show the details including the quest targets.  


## Sensormanager
You can see the status and stop, pause or stop the sensors. Currently only the _LocationSensors_ and _AccelarionSensor_ are implemented. They are build in (Android) sensors so you can't stop them (only pause).

