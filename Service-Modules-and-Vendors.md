IGX is designed in way that allows different portions of functionality provided by Facebook Instant Games (IG) to be replaced by different back-ends. At this moment in time the following service modules are available:
<ul>
<li>GameService - Provides basic initialisation for specific back-ends</li>
<li>StorageService - Provides access to server side data storage</li>
<li>UserService - Provides user login, registration, account management, profile access etc..</li>
<li>LeaderboardsService - Provides access to leaderboards</li>
<li>MessagingService - Provides access to user to user messages (this is not available in IG, but can be used to augment IG)</li>
<li>ReferralService - Provides access to referral code generation (this is not available in IG, but can be used to augment IG)</li>
<li>ShareService - Provides access to social sharing</li>
<li>AnalyticsService - Provides access to analytics</li>
<li>AdsService - Provides access to monetisation with adverts</li>
<li>PaymentsService - Provides access to monetisation with in-app purchases</li>
<li>ChatService - Provides access to user to user chat</li>
<li>DebugService - Provides on device console logging debugging</li>
</ul>

Each service module may have a variety of different back-ends that provide the actual implementation of the service. A back-end provider is called a vendor. For example, the AdsService can use the Unity, CrazyGames or GameDistribution vendors to provide the back-end functionality.

When creating the service module you can inform IGX which vendor you intend to use, e.g.:

```
new AdsService("crazygames");
```
or
```
new AdsService("gamedistribution");
```
## Supported vendors
<ul>
<li>xtralife - Provides GameService, StorageService, UserService, LeaderboardsService, MessagingService, ReferralService</li>
<li>kongregate - Provides GameService, UserService, AnalyticsService, PaymentsService, ShareService, ChatService</li>
<li>crazygames - Provides AdsService</li>
<li>poki - Provides AdsService</li>
<li>swag - Provides StorageService, UserService, LeaderboardsService and limited AnalyticsService</li>
<li>gamedistribution - Provides AdsService</li>
<li>adinplay - Provides AdsService</li>
<li>google - Provides AnalyticsService</li>
<li>paypal - Provides PaymentsService</li>
<li>generic - Provides ShareService</li>
<li>unity - Provides GameService, StorageService, UserService, LeaderboardsService, AnalyticsService, PaymentsService, ShareService, DebugService</li>

</ul>

Additional vendors will be added over time.

## Supported API's
Before you use functions within a service you should check that it is available. For example to query if it is safe to use FBInstant.shareAsync(), you can do the following:
```
if (FBInstant.getSupportedAPIs().includes("shareAsync"))
{
    // Safe to use
}
```
***
Help keep this project alive by donating
[![paypal](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=HJFSS5LUSNKMG)