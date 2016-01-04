## Summary

>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

This page describes how you configure the BVRecommenationsManager in your iOS project so you can begin to use the funcionality of the BVRecommendations SDK module.

**NOTE:** Make sure you have your API Key and Client ID before configuring the managers!

Also, you can check out the product recommendations example app under `/Example/BVProductRecsExample`!


## Install the SDK
1. Add the following line to your `Podfile`, if not already there:

    ```ruby
    pod 'BVSDK'
    pod 'BVSDK/BVRecommendations'
    ```


  > **TIP**: If using Swift, make sure to add the `use_frameworks!` line to your Podfile! This alleviates the need to add an Objective-C bridging header. If you are using an Objective-C briding hearder in your Swift project please refer to [Apple's documentation on the process](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html#//apple_ref/doc/uid/TP40014216-CH10-ID126).

1. Install the BVSDK with:

   ```ruby
   $ pod install
   ```

## Configure the BVRecommendations Module:

### Objective-C

Include the following headers in your project:

```objective-c
#include <BVSDK/BVSDK.h>
#include <BVSDK/BVRecommendations.h> 
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
[BVSDKManager sharedManager].staging = YES; // set to NO for production!
[BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
[BVSDKManager sharedManager].apiKeyShopperAdvertising = @"YOUR_API_KEY";
[[BVSDKManager sharedManager] setLogLevel:BVLogLevelError]; // Default is BVLogLevelError
```

### Swift

Add the following to your Objective-C Bridging Header:

```objective-c
#include <BVSDK/BVSDK.h>
#include <BVSDK/BVRecommendations.h> // Optional only if you are using the BVRecommendationsUI SDK module
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
BVSDKManager.sharedManager().staging = true // Set to false for production!
BVSDKManager.sharedManager().clientId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyShopperAdvertising = "YOUR_API_KEY"
BVSDKManager.sharedManager().setLogLevel(BVLogLevel.Error) // Default level is Error
```

### Set User Information

Once a user is authenticated inside your user login workflow, set user information inside the `BVSDKManager sharedManager` object. 

>**NOTE:** The userAuthString created with [your existing Bazaarvoice implementation logic](http://knowledge.bazaarvoice.com/wp-content/conversations/en_US/KB/Default.htm#Authentication/Site_authentication/Tech_integration_site_auth.htm%23Generate) needs to be given to the `BVSDKManager sharedManager` object. However, the steps to encrypt your userAuthString are still applicable even if you are not a Conversations client.
  
#### Example Authentication String - for testing purposes

If you don't have an authorization token set up yet, please refer to the example in [User Authentication Token](BVSDK-UserAuthentication)

## Use the BVGetShopperProfile API

At this point you should be able to fetch a shopper profile with product recommendations. Results will be present in a BVShopperProfile model object. 

Here's an example of utilizing the recommendations API:

**Objective-C**

```objective-c
	BVGetShopperProfile *recs = [[BVGetShopperProfile alloc] init];
  
    [recs fetchProductRecommendations:50 withInterest:nil withCompletionHandler:^(BVShopperProfile * _Nullable profile, NSError * _Nullable error) {
        // completion
        if (!error && profile){
            // success, we now have the shopper profile recommendations.
        } else {
            // handle error
        }
    }];
```

**Swift**

```swift
	let shopperProfileAPI : BVGetShopperProfile = BVGetShopperProfile()
        
    shopperProfileAPI.fetchProductRecommendations(25, withInterest: nil) { (profile, error) -> Void in
        // Competion
        if profile != nil && error == nil {
            print("shopper profile: \(profile)")
        } else {
            print("error: \(error?.localizedDescription)")
        }
    }
```