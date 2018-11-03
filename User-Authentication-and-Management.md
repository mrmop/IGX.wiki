Depending upon which vendor you use as the main back-end for game services (currently only Xtralife is supported), different types of user authentication and management will be available. As this service module is very important and Facebook Instant Games SDK does not provide any extra user management functionality, a lot of additional functionality has been added via FBinstant.ext to make the connection between your game and its users more meaningful. Lets begin by looking at user authentication and login

## Anonymous User Login
By default the default Xtralife UserService back-end will automatically create an anonymous user account for users that have just started to play your game. This is fine for most purposes and if you are happy with this set up then you do not need to do any more. However, because the users login data is persisted in the browser when the user plays your game from a different device they will be given a new user account and will lose all of their game progress.

Out of the box, IGX will log all users in anonymously.  If you would like to take over the login process yourself then you can disable auto anonymous login by setting FBInstant.options.allowAnonymous to false

## Login with Email
Lets take a look at how to log a user in via email and password:
```
if (FBInstant.ext !== undefined)
{
    FBInstant.ext.loginWithEmailAsync(email, password, options).then(function(error, gamer) {
        if (error === null)
            // Logged in successfully
    });
}
```

## Login with Facebook
Before you can login to Facebook you must firstly initialise Facebook:
```
LibSocial.Facebook.Init("facebook_app_id", function(response) {
})
```
You will need to create an app on Facebook in order to obtain a Facebook App ID.

Lets take a look at how to log a user in via Facebook:
```
if (FBInstant.ext !== undefined)
{
    LibSocial.Facebook.Login(function(response) {
        FBInstant.ext.loginWithFacebookAccessTokenAsync(response.authResponse.accessToken).then(function(error, gamer) 
        {
            if (error !== null)
                // Logged in with Facebook
        });
    });
}
```
Once the user is conncted and logged in via Facebook, their name, email address and Facebook profile picture url will be stored in the users profile.


