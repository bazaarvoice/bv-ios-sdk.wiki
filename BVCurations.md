## Summary

>**NOTE! Using the Curations BVSDK module requires you have your client id, API key and feed groups ready. If you need assistance please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**.

The Curations module provides a fully customizable UICollectionView you can easily add to your iOS project. Installation and configuration instructions are given below. Or, if you just want to dig into the code, see the Curations example project under `/Example/Curations`. 

## Install the SDK
Add the following line to your `Podfile`:

```ruby
pod 'BVSDK'
pod 'BVSDK/BVCurations'
```

Install the BVSDK with:

```ruby
$ pod install
```

Then you can open the corresponding `.xcworkspace` file CocoaPods has created.

## Configure the Curations Module:

### Objective-C

Include the following headers in your project:

```objective-c
#include <BVSDK/BVCurations.h>
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
[[BVSDKManager sharedManager] setClientId:@"YOUR_CLIENT_ID"];
[[BVSDKManager sharedManager] setApiKeyCurations:@"YOUR_API_KEY"];
[[BVSDKManager sharedManager] setStaging:YES];  // Set to NO for production!
```

### Swift

Add the following import statement to your `AppDelegate` and any Swift files that reference the BVSDK:

```swift
import BVSDK
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function. Make sure to add your own API key and client ID!

```swift
BVSDKManager.sharedManager().clientId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyCurations = "YOUR_API_KEY"
BVSDKManager.sharedManager().staging = true;  // Set to false for release!
```

## iOS 9 considerations
Many product images are hosted via `http` still. iOS 9 will prevent those images from loading, causing product recommendations to look bad. To allow images to load properly, see the instructions provided in [iOS 9 Considerations](iOS-9-Considerations.md).