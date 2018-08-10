# Login Kit
Login Kit lets your users authenticate with Snapchat and bring their existing identity into your app. It uses OAuth, with Snapchat as the identity provider.

### Understanding Scopes
Scopes let your application declare which Login Kit features it wants access to. If a scope is toggleable, the user can deny access to one scope while agreeing to grant access to others.

Login Kit offers the following scopes:

* https://auth.snapchat.com/oauth2/api/user.external_id: Grants access to a stable user ID specific to your app
* https://auth.snapchat.com/oauth2/api/user.display_name: Grants access to the user's Snapchat display name
* https://auth.snapchat.com/oauth2/api/user.bitmoji.avatar: Grants access to the user's Bitmoji avatar; toggleable by user

## iOS
Login Kit iOS gives you access to two Snapchat features, login and identity. Logging in via Snapchat removes the obstacles of signup and login for new users. The display name and Bitmoji avatar give users a familiar identity within your app.

### Requirements
* Client ID from the developer portal **_(see below in DIY section)_**

* iOS version 10.0+

### Getting started
In your app project in Xcode, add SCSDKCoreKit.framework and SCSDKLoginKit.framework into General > Embedded Binaries.

**Add the following fields in your application’s Info.plist file:**

* SCSDKClientId (string): Your application’s client ID **_(see below in DIY section)_**
* SCSDKRedirectUrl (string): The URL that will handle and complete login requests; must be a valid URL in the form foo://bar — without bar, redirects will fail **_(see below in DIY section)_**
* SCSDKScopes (string-array): The scopes of access your application will request from the user; see Understanding Scopes section above
* LSApplicationQueriesSchemes (string-array): Must contain snapchat, bitmoji-sdk, and itms-apps
* CFBundleURLSchemes (string-array): Must contain your redirect URL’s scheme — so if your redirect URL is my-app://abc/xy/z, this field would contain my-app

**Note:** In the [Snap Kit developer portal](https://kit.snapchat.com/portal/apps/), add the same URL you put in Info.plist to your app's Redirect URLs. Without this, you'll get an error when your app tries to open Snapchat for OAuth.

### _*DIY INSERT START*_

**SCSDKClientId**

The **SCSDKClientId** is the Development App Info **OATH CLIENT ID** for development purposes, and the App Info OAUTH CLIENT ID for production

It's the one on the right in this screen grab

![Dev portal](https://github.com/bbookman/Snapchat-Snap-Kit-DIY-Docs/blob/master/images/devportal1.png)

**SCSDKRedirectUrl**

The SCSDKRedirectUrl and the CFBundleURLSchemes are related, as well as the value to place in the Snapchat Developer Portal.

The values **can be** completely made up.  As long as the values match and are **unique** (see below).  For example, if my app is named _This Crazy App_ I could set these values:
```xml
<key>CFBundleURLSchemes</key>
                <array>
                    <string>thiscrazyapp</string>
                </array>
```
And
```xml
<key>SCSDKRedirectUrl</key>
        <string>thiscrazyapp://myapp</string>
```

Then you would add **thiscrazyapp://myapp** to the Snapchat Developer Portal in the Redirect URLs section by clicking the Add button to the right

_A note from a snapchat dev:_

> The redirect URL itself doesn't need to have any meaning associated with it - so in general, the only real criteria would be to pick a URL with a scheme that is unlikely to collide with a scheme of another app.

> If your app already has a URL scheme that it uses, then you'd probably just want to reuse that. Otherwise, a URL scheme of _yourfirstandlastname_ might work well for you. In your case then, you may want to use the redirect URL _yourfirstandlastname_://snap-kit/auth.

### _*DIY INSERT END*_