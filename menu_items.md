![Menu Items](img/img_plugin_menu_items_v1.1.png)

There are a few custom menu items for the Thingspeak plugin:

- *Check for Plugin Updates*  
Selecting this option will test whether there is an available update to 
the Thingspeak plugin. This option doesn’t require you to have an email 
account configured in Indigo (it will notify you in the Indigo log 
instead.)

- *Enable/Disable All Devices*  
These two menus items can be used to quickly enable (or disable) all 
Thingspeak plugin devices.

- *Toggle Debugging*  
This will toggle the debug option at whatever level is currently set in 
the plugin configuration dialog. If debug is on, selecting this option 
will turn it off (and vice versa.)

_ *Clear Channel Data...*  
This tool allows you to clear all data from a Thingspeak channel. When 
you select this menu item, a dialog box will appear that allows you to 
select the channel to clear. The data will not be cleared until you 
select a channel and click on the "Clear" button. 

DANGER: Changes made using this tool are permanent and cannot be undone.

- *Create a channel...*  
This tool allows you to create a new channel on the Thingspeak server. 
When you select this menu item, a dialog box will appear that allows 
you to configure the channel. All items in this dialog are optional--
if you do not enter an element, Thingspeak will populate the element 
for you. Regardless of the information used to create the channel, you 
can always change it later. (Note that if you are running a local 
Thingspeak server, you will need to configure the device to work with 
your server so that's technically not optional.)

- *Delete a Channel...*  
This tool allows you to delete a channel from the Thingspeak server. 
When you select this menu item, a dialog box will appear that allows 
you to select the channel to delete. The channel will not be deleted 
until you select a channel and click on the "Delete" button. 

DANGER: Changes made using this tool are permanent and cannot be undone.

- *List Channels*  
This tool allows you to print a list of available Thingspeak channels to 
the Indigo Event Log. This action happens immediately. No changes are 
made to your channels or your data by using this tool.

- *Update Channel Info...*  
This tool allows you to change channel settings for existing Thingspeak 
channels. The plugin reaches out to the Thingspeak server to get a list 
of available channels, so it may take a moment to open. Select the 
channel to change using the dropdown menu. Once you select a channel, 
the plugin will reach out to the Thingspeak servers again to get the 
current information for the channel you selected and will populate the 
fields with that data. Make any needed changes to the data fields and 
then select the "Update" button. Once you select the Update button, 
the changes will be committed -- but if you make a mistake or change 
your mind, you can reuse the tool to fix any problems. You can hover 
your mouse cursor over each field to get helpful hints on ways to 
configure the information.

- *Upload Data Now*  
This will cause the plugin to initiate a refresh cycle outside the 
scheduled update. This will not be successful if the last update was 
less than 15 seconds ago. This is a (completely reasonable) time limit 
imposed by Thingspeak—not imposed by the plugin (that is, unless you 
are running your own server or have a paid plan with Thingspeak. In 
these cases, there is no limit to the number of uploads).
