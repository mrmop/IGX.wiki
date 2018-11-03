IGX has two ways to pass data between users:
<ul>
<li>Sharing</li>
<li>Messaging</li>
</ul>

# Sharing data via the URL
IGX supports sharing of the URL where the game is hosted along with information about the games state which is encoded into the URL. Any game launched from the shared URL will be have access to the data that was shared via the entry point data.
Below is an example that shows how to get data that was shared via the games URL:

```
var shared_data = FBInstant.getEntryPointData();
```
This returns an object containing the data that was shared via the URL

## Setting up sharing
IGX requires that the ShareService has been created during the set up process before sharing can occur. The following options can be set prior to creating the share service to customise what and how things are shared:
```
FBInstant.options.shareOptions.shareURI = window.location.origin + window.location.pathname; // URL to share
FBInstant.options.shareOptions.dlgWidth = 600; // Default is 600
FBInstant.options.shareOptions.dlgHeight = 400; // Default is 400
```
Once options are set you should create an instance of the share service module using:
```
new ShareService("generic");
```
Note that if you called FBInstant.createDefaultServices() to create the default services then you should not recreate the share service module.

## Sharing data

To share data via the URL we can call:
```
FBInstant.shareAsync({
    intent: "INVITE",
    image: NULL,
    text: "i JUST SCORED 100 POINTS",
    data: { data: my_shared_data },
})
.then(function(){
    // Shared successful
}).catch(function(error) {
    // Sharing error
});
```

By default sharing takes place via the 

