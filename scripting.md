***Under construction.***

`com.fogbert.indigoplugin.thingspeak`

The framework of the entire environment as it relates to Indigo is very 
straightforward. Indigo talks through the plugin to the Thingspeak 
servers to allow users to upload data from their Indigo installations 
to the Thingspeak data network. Communication is bi-directional and 
presently happens through routine calls using common Python communication 
protocols. Plugin users choose a predefined upload interval through a 
standard plugin configuration setting, the plugin reaches out to the 
Thingspeak servers and uploads/downloads data, and Thingspeak responds 
with a message denoting success (or lack thereof.) This plugin is 
designed to work with Indigo 6.0 and above and is therefore compatible 
with Python 2.6. I will do my best to account for other implementations 
where possible, but sometimes I will not be able to do that when it 
would cause a loss of functionality or break existing frameworks. I 
will also work to continue to keep the plugin current as Indigo, its 
Python implementation and the Thingspeak API evolve over time.
