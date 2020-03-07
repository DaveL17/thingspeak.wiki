The THingspeak plugin requires system resources that should be available with newer OS X 
installations and should run "out of the box". I can't guarantee compatibility with newer 
versions of the resources listed below, but I will do my best to keep on top of any changes to 
OS X or Indigo that might affect the plugin's operation.

| Resource | Version|
|:---:|---|
| Indigo   | The plugin requires Indigo 7. It is not compatible with prior versions of Indigo. |
| Internet | The plugin requires Internet access.
| Mac OS X | High Sierra (10.13) or later. |
| Python   | The plugin requires v2.7. |

#### Framework
The framework of the entire plugin as it relates to Indigo is very 
straightforward. The plugin communicates with the Thingspeak service
which returns data pertaining to individual actions. Communication is 
bi-directional, and presently happens through routine calls using common 
Python communication protocols.
