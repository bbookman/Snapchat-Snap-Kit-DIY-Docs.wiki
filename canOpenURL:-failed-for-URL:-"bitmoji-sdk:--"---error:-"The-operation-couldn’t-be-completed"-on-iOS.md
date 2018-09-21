I get this error while tapping on Create Bitmoji [using the code here](https://github.com/Snap-Kit/bitmoji-sample)

```
-canOpenURL: failed for URL: "bitmoji-sdk://" - error: "The operation couldn’t be completed. (OSStatus error -10814.)"
```

# Resolution
Missing bitmoji-sdk in your LSApplicationQueriesSchemes in the Info.plist file

```xml
 <key>LSApplicationQueriesSchemes</key> 
 <array> 
 	<string>snapchat</string> 
 	<string>bitmoji-sdk</string> 
 	<string>itms-apps</string> 
 </array> 
```

[See the full gist for Info.plist](https://gist.github.com/bbookman/dc940b9c1d14201fe5b1a01a90d4f801)