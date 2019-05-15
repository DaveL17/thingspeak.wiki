![Configuration Menu](img/img_plugin_config_dialog_v1.1.png)

All settings that affect the plugin’s overall operations are found in the 
Plugin Configuration dialog. The settings are divided into four sections: 
Upload Settings, Optional Settings, Plugin Update Notification Settings, 
and Debug Settings.

- *Upload Settings*  
Thingspeak Upload Settings apply to all operations of the plugin. There 
are three settings: API Key, Log File Path, and Local Server.

- *API Key*  
The API Key is your main Thingspeak Account API key. You can find it 
in your account settings on the Thingspeak website -- this is not the write 
key for an individual Thingspeak channel. (The plugin should be able 
to determine the appropriate keys for each channel as needed.)

  This key is required in order for the plugin to be able to communicate 
with the Thingspeak server and is used in constructing Thingspeak API 
calls (like uploading data and configuring Thingspeak Channels). This 
key is only retained locally (on the user's Indigo Server) and is only 
transmitted to the Thingspeak service.

- *Log File Path*  
The log file path is used to designate where you would like the plugin's 
log file to be saved. The default location is: '/Library/Application 
Support/Perceptive Automation/Indigo 7/Logs/Thingspeak Log.txt'; however, 
you can set this path to any location that the Indigo Server can access.

- *Local Server*  
The Local Server setting allows for installations where a Thingspeak 
Server is running on the local LAN. If you don't have a local server 
running, or don't know what any of this means, leave this setting 
unchecked.

- *Optional Settings*  
The plugin maintains a number of optional settings regarding aspects 
of your Thingspeak Plugin framework. These settings are entirely 
optional and can be left at their default settings. You can also choose 
to populate some and not others (although it would be weird to set 
latitude and not longitude I suppose.) They are provided because it is 
possible to upload this information to your Thingspeak channels should 
you choose to do so. The settings here will pertain to all of your 
Thingspeak devices.

- *Latitude and Longitude*  
Latitude and Longitude are decimal values, and the sign of each number is 
important. A wrong sign here could accidentally put you on the other side 
of the world.

- *Elevation*  
The elevation value is a whole number integer and is measured in meters 
(and can also be negative.)

- *Twitter ID*  
Thingspeak supports integration with Twitter through its Thingspeak 
Apps. In order to use the Twitter functionality, you must first log in 
to your Thingspeak account and enable the ThingTweet app. Once enabled, 
enter the registered Twitter username in the Twitter textfield. In order 
to be useful, you must also complete a device-specific setting (discussed below).

- *Plugin Update Notifications (optional)*  
The plugin update notification settings tell the plugin to alert you 
when a new version of the plugin is available. To enable notifications, 
check the appropriate box and enter a valid email address. This facility 
also requires that the user enable Indigo’s facility to send and receive 
email messages. The plugin does not send messages on its own or collect 
any information about usage. All personal information is stored on the 
user’s machine.

- *Debugging*  
If things aren’t working the way that you expect them to, turning on the 
debugging facility within the plugin can help us isolate the cause, and 
the output is tremendously useful when reporting bugs. There are three 
levels of debug logging—Low, Medium and High. Selecting Low, provides a 
minimal amount of debug logging (might still be a lot, really.) Medium 
provides for a pretty massive amount of logging (but keeps all sensitive 
data like API Write Keys from being displayed.) A setting of High will 
allow this sensitive information to be logged, so use with care when 
posting log results to a public place.

That’s the extent of the settings that affect the overall operation of 
the plugin. But we’re still not done setting up our Thingspeak Plugin 
implementation. Now we must create devices that will manage the data 
that we want to upload.
