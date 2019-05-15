![Configuration Menu](img/img_device_config_dialog_v1.1.png)

Thingspeak Plugin Devices are where most of the magic happens. Begin by 
creating a new Thingspeak device within Indigo. There is only one device 
model available—Thingspeak Data Upload Device:

- *Channel*  
Select the channel that you would like to link to this device from the 
dropdown menu. Note that each time you open a device settings dialog, 
the plugin will reach out to the Thingspeak server to obtain the current 
list of available channels. As a result, it may take a few moments for 
the dialog to open.

- *Upload Interval*  
Each Thingspeak plugin device has its own upload interval. Select from 
the list of available options using the Upload Interval dropdown menu. 
Note that Thingspeak will not accept upload intervals shorter than 15 
seconds for free plans. If there is a call for upload frequencies shorter 
than 15 seconds, please contact me (this may be especially useful for 
installations that run a local Thingspeak server).

- *Tweet*  
If you have a valid Twitter username linked to the ThingTweet App (see 
Thingspeak Apps for more information), the plugin will send the Tweet 
text along with the rest of the payload. If you do not have a valid 
Twitter username linked to ThingTweet, the text entered here will be 
ignored.

- *Things*  
Each Thingspeak Device can contain up to 8 data elements for upload (a 
limitation imposed by Thingspeak, not by the plugin); however, you can 
create as many Thingspeak Data Upload devices as you wish. Data elements 
are added in the following few steps: 1) Select the source for your data 
from a list of all Indigo devices and variables, and 2) select the 
corresponding value. Select as many or as few as you wish. It isn't 
necessary to start with the first element. For example, you may only 
want to update Thing 4 on that particular Thingspeak channel.

When you’re done adding Things, give your new Thingspeak device a name 
and then exit the Edit Device dialog box.

After the plugin has had a chance to cycle and upload your data, several 
custom device states will be populated with select information. The data 
that appears in the custom device states is based on the communication 
with the Thingspeak servers and represents the data that Thingspeak 
received from you. In other words, this is the information as in appears 
on the Thingspeak servers. The data include the channel ID, the timestamp 
of the record, and the entry ID.

During the course of operation, the plugin will provide useful information 
via the Indigo User Interface.

- *Icons*  
The corresponding icon for each device will change depending on that 
device's status.

- *Green*  
All is well. Each time the plugin cycles, the Indigo State column will 
display, "enabled", "processing", and if all has gone according to plan, 
"OK".

- *Gray*  
The device is offline. For example, if you disable communication for the 
device in the Indigo UI, the icon will display gray, and the Indigo 
State will change to "disabled".

- *Red*  
An error has occurred. For example, if the Thingspeak servers are 
unreachable, the icon will display red and "no comm" will appear in the 
Indigo State column.

