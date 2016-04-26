## Summary

>**NOTE!** Using the Curations BVSDK module requires that you have your Client Id, Curations API key and feed groups ready. If you need assistance please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com).

The Curations module provides support for the **Curations REST API** and **Curations Custom Post API**:

  * **Curations REST API** - This support provides a fully customizable subclassed UICollectionView: `BVCurationsCollectionView`. This support allows you to quickly configure Curations REST API calls and display your custom feed groups with any UI sytling you choose. Using the `BVCurationsCollectionView` also will provide you with useful analytic reporting on impressions and user interactions for generating ROI reports. For a code walkthrough, see [Curations REST API](./Curations-REST-API).

  * **Curations Custom Post API** - Allows your users to submit custom photos and comments to your moderated Curations account. For a code walkthrough, see [Curations Custom Posts](./Curations-Custom-Posts)

Installation and configuration instructions are given below. Or, if you just want to dig into the code, see the Curations example project under `/Example/Curations`. 

Before you get started with the Curations support, you will need to configure your project with the `BVCurations` module.

## Install the SDK

>**NOTE!** These instructions show how to configue Curations using CocoaPods. If you are not using CocoaPods and installing the sources manually, please see the [manual install instructions](./BVSDK-Installation#manual-installation).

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

## Configure the Curations Module with `BVSDKManager`:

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
