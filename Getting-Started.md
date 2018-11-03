# Getting Started with IGX
IGX is based on the Facebook Instant Games (IG) SDK. You can find out more about this SDK at <a href="https://developers.facebook.com/docs/games/instant-games/sdk/">here</a>. As the base functionality of IGX is based on FBInstant and is meant primarily as a way to deploy Instant games to web, IGX provides a like for like replacement of most of the SDK. There is a little set up to do beforehand, but once that's done, using IGX its just like using FBInstant.

The main object that provides the interface to IGX is called FBInstant. All calls go through this object to ensure that code remains compatible with Facebook Instant Games. There is additional functionality available within IGX that is not available for IG, this is accessible via the FBINstant.ext object. This will be covered later.

## Boot up
To start using IGX we use the same initialisation process as IG:
```
    var fb_init = false;
    FBInstant.initializeAsync().then(function()	{
        fb_init = true;
    });
```
Load your resources at this point, when resources have finished loading we can start the game:

```
    FBInstant.startGameAsync().then(function()
    {
        // Launch game if fb_init is true, if not then wait for it to become true then launch game
    }).catch(function(e) {
        // Error occurred
    });
```




