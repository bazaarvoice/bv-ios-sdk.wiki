## Summary

This page describes how to get the BVSDK up and running, and how to use the Conversations API in your app.

## Contents

1. [Installation](#install-the-sdk)
1. [Initialize the BVSDK](#initialize-the-bvsdk)
2. [Construct the API Request](#construct-the-api-request)

## Install the SDK
1. Add the following line to your `Podfile`, if not already there:

    ```ruby
    pod 'BVSDK'
    ```


  > **TIP**: If using Swift, make sure to add the `use_frameworks!` line to your Podfile! This alleviates the need to add an Objective-C bridging header. If you are using an Objective-C briding hearder in your Swift project please refer to [Apple's documentation on the process](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html#//apple_ref/doc/uid/TP40014216-CH10-ID126).

1. Install the BVSDK with:

   ```ruby
   $ pod install
   ```

1. Open the newly created workspace:

   ```ruby
   $ open ConversationsTutorial.xcworkspace
   ```

   Your XCode project should look like this:

   [[/img/conv_tut_project_created.png|width=510px]]

## Initialize the BVSDK

### Objective-C

Include the following header in your project:

```objective-c
#include <BVSDK/BVSDK.h>
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
[BVSDKManager sharedManager].staging = YES; // set to NO for production!
[BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
[BVSDKManager sharedManager].apiKeyConversations = @"YOUR_CONVERSATIONS_API_KEY";
[[BVSDKManager sharedManager] setLogLevel:BVLogLevelError]; // Default is BVLogLevelError
```

### Swift

Add the following to your Objective-C Bridging Header:

```objective-c
#include <BVSDK/BVSDK.h>
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
BVSDKManager.sharedManager().staging = true  // Set to false for production!
BVSDKManager.sharedManager().clientId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyConversations = "YOUR_CONVERSATIONS_API_KEY"
BVSDKManager.sharedManager().setLogLevel(BVLogLevel.Error) // Default level is Error
```




## Construct the API Request

At this point you should have the BVSDK installed and initialized, so we can now make an API call to the Conversations API. From here on out, this guide is going to be using Swift 2.0 in Xcode 7.1.

1. Open up `ViewController.swift` and add the `BVDelegate` protocol to your `ViewController` class as well as the BVSDK import.

	```swift
  import UIKit
  import BVSDK

	class ViewController: UIViewController, BVDelegate {
	```

1. Add the API response delegate.

	We'll use this callback to get the successful response. Also, inspect the other optional protocols you can use in `BVDelegate`.

	```swift
	func didReceiveResponse(response: [NSObject : AnyObject]!, forRequest request:
AnyObject!) {
       print("Raw Response: ", response)
	}
	```

1. Make an API call.

	In the `viewDidLoad` function of `ViewController.swift` make an API call to get some recommendations:

	```swift
	let request = BVGet(type: BVGetTypeReviews)
    request.sendRequestWithDelegate(self)
	```

1. Finally, run the application and check the console for a successful API call.

	[[/img/conv_tut_final_run.png]]

	**NOTE:** In more complex applications, it is the client's responsibility to set the request delegate to nil within the view controller's dealloc method. This prevents the case that the delegate is deallocated before a response is received. Since this is a single view application, it is not necessary for the purposes of this guide. See the references applications for examples.

1. **Next steps**

	In order the get more familiar with the Conversations module APIs, you should become familiar with the `BVGet` and `BVPost` classes which are used to construt all the Conversations API calls. All explore the [Examples](BVSDK-Examples) in the `Examples/` folder of the SDK from this repository.