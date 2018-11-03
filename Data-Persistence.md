IGX supports saving user game data sever side allowing the user to play a game from any device and continue play from where  they left off. User data is also stored to the browser local storage as a back-up just in case.

## Saving User Data
```
var data = {
    best_scores: [100, 200],
    name: "Mat",
};
FBInstant.player.setDataAsync(data_object)
.then(function() {
});
```
Note that saving uses add and replace. If a property already exists then it will be replaced, if a property does not exist then it will be added. This enables small amounts of data to be saved as and when required, rather than having to save the entire state very time.

## Restoring User Data
```
FBInstant.player.getDataAsync(["best_scores", "name"])
.then(function(data) {
    // Data loaded {best_scores, name}
}).catch(function(error) {
    // Error loading data
});
```
