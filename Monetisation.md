IGX provides two ways to help monetise games:
<ul>
<li>Adverts</li>
<li>In-app purchases</li>
</ul>

## Monetisation with Adverts
Depending upon which ad provider you choose to work with, you will have access to rewarded or none rewarded adverts (usually video). 

## Setting up adverts
Depending upon which ad provider you choose you will need to provide different optionsto FBInstants.options.adOptions. The two options that are a must are callbacks which fire when an ad is started or finished, this enables you to pause your game and music / audio in the background as this is usually a requirement for showing video ads:
```
FBInstant.options.adsOptions.startedCallback = PauseAudio;
FBInstant.options.adsOptions.finishedCallback = ResumeAudio;
```
Here we assign functions that pause audio when an ad is started and resume audio when the ad is finished.

Once all ad options are set up you can create an instant of the AdsService module for your chosen ad vendor. Lets take a look at an example which creates an ad service that is serviced by Crazy Games.
```
new AdsService("crazygames");
```

## Checking availability of adverts
Before we can request any adverts we need to ensure that adverts are supported:
```
var supportedAPIs = FBInstant.getSupportedAPIs();
if (supportedAPIs.includes("getInterstitialAdAsync"))
    // Interstitial ads are supported
if (supportedAPIs.includes("getRewardedVideoAsync"))
    // Rewaraded video ads are supported
```

## Requesting and displaying interstitial adverts
An example showing how to request an interstitial advert:
```
var preloadedAd; // Has to be stored so we can play it at a later time
FBInstant.getInterstitialAdAsync(placement_id,
    ).then(function(interstitial) {
        preloadedAd = interstitial;
        return interstitial.loadAsync();
    }).then(function() {
        // Interstitial preloaded
    }).catch(function(err){
        // Interstitial failed to preload
    }
);
```
An example showing how to play an interstitial advert:
```
preloadedAd.showAsync()
.then(function() {
    // Ad shown
}).catch(function(e) {
    // Error showing ad
});
```
## Requesting and displaying rewarded video adverts
An example showing how to request a rewarded video advert:
```
var preloadedAd; // Has to be stored so we can play it at a later time
FBInstant.getRewardedVideoAsync(placement_id,
    ).then(function(rewarded) {
        preloadedAd = rewarded;
        return rewarded.loadAsync();
    }).then(function() {
        // Rewarded ad preloaded
    }).catch(function(err){
        // Rewarded ad failed to preload
    }
);
```
An example showing how to play a rewarded video advert:
```
preloadedAd.showAsync()
.then(function() {
    // Ad shown
}).catch(function(e) {
    // Error showing ad
});
```






