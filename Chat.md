IGX supports user to user chat via the Chat Service.
## Setting up Chat Service
Before creating the chat service you should set up any chat specific options, these can vary from vendor to vendor. The example below shows the set up for Kongregate:
```
FBInstant.options.chatOptions.messageSentCallback = function(event)
{
}
FBInstant.options.chatOptions.messageReceivedCallback = function(event)
{
}
```
The chat service is created in the same way as other services, e.g:
```
new AnalyticsService("kongregate");
```
## Starting Chat
An example showing how to start chat is shown below:
```
FBInstant.ext.chatStartAsync({name: "My Chat", description: "My games chat", options: {size:0.75}}).then(function() {
});
```
## Ending Chat
An example showing how to end chat is shown below:
```
FBInstant.ext.chatEndAsync().then(function() {
});
```
## Sending a Chat Message
An example showing how to end chat is shown below:
```
FBInstant.ext.chatSendAsync({message: "Hello", username: "username1"}).then(function() {
});
```

Note that creating the Kongregate service provider via createDefaultServices() automatically creates a chat service for you.
***
Help keep this project alive by donating
[![paypal](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=HJFSS5LUSNKMG)