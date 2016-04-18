## Summary

The BVAdvertising module allows use of Bazaarvoice's powerful shopper segment data with Google Mobile Ads. The BVAdvertising module is architected so that you can implement the [DFP (Doubleclick For Publishers) SDK](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/quick-start), and pair it with Bazaarvoice's shopper segment functionality easily.  

Contact Bazaarvoice about setting up targeted ads in DFP, and to get your `apiKeyShopperAdvertising ` (required below) and DFP `adUnitId`'s.  

### Install BVAdvertising: 
Simply add the following lines to your Podfile (if not already there):
```ruby
pod 'BVSDK'
pod 'BVSDK/BVAdvertising'
```
and run `$ pod install` to install the SDK.  
  
Not using Cocoapods? Using Swift? See [[BVSDK-Installation]] for more information.


### Configure the BVAdvertising Module: 

**Objective-C**

Include the following header in your project:

```objective-c
#import <BVSDK/BVSDK.h>
#import <BVSDK/BVAdvertising.h>
```
Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
[BVSDKManager sharedManager].staging = YES; // set to NO for production!
[BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
[BVSDKManager sharedManager].apiKeyShopperAdvertising = @"YOUR_API_KEY";
```

**Swift**

Import the SDK wherever needed:

```swift
import BVSDK
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
BVSDKManager.sharedManager().staging = true // Set to false for production!
BVSDKManager.sharedManager().cliendId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyShopperAdvertising = "YOUR_API_KEY"
```

---

### Set User Information

Once a user is authenticated inside your user login workflow, set user information inside the `BVSDKManager sharedManager` object. 

>**NOTE:** The userAuthString created with [your existing Bazaarvoice implementation logic](http://knowledge.bazaarvoice.com/wp-content/conversations/en_US/KB/Default.htm#Authentication/Site_authentication/Tech_integration_site_auth.htm%23Generate) needs to be given to the `BVSDKManager sharedManager` object. However, the steps to encrypt your userAuthString are still applicable even if you are not a Conversations client.
  
#### Example Authentication String - for testing purposes

If you don't have an authorization token set up yet, please refer to the example in [User Authentication Token](BVSDK-UserAuthentication)

---
## Implementation  
Users of this SDK are asked to implement ads using [DFP's SDK for iOS](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/quick-start). Contact Bazaarvoice about serving ads in your app to get everything properly set up in DFP. Once ads are implemented, continue on below:

Adding targeting data to your advertisements is simple. For every `DFPRequest` that you use, set the `customTargeting` property as follows:
```objective-c
...
DFPRequest *request = [DFPRequest request];
request.customTargeting = [[BVSDKManager sharedManager] getCustomTargeting];
...
```  
This sends along necessary information to DFP to properly target ads for that user.

#### Upgrading from old versions of BVSDK
Previously, DFP's SDK was included with the BVSDK, and users were asked to use special subclasses, like using `BVTargetedRequest` instead of `DFPRequest`. However, we've simplified this process greatly.  
Now, users of Bazaarvoice Advertising are asked to implement DFP ads on their own, following their [excellent documentation](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/quick-start).  
After ads are implemented and working well, adding in targeting information is a one-line change, described above.  

Specifically, once you upgrade your BVSDK installation:  
* Change `BVTargetedAdLoader` to `GADAdLoader`  
* Change `BVTargetedRequest` to `DFPRequest`  
* Change `BVTargetedInterstitial` to `DFPInterstitial`
* Change `BVTargetedBannerView` to `DFPBannerView`  

---
### Contextual Interests

BVAdvertising is structured around categories that products belong to. The list is fully defined in `BVContextualInterests.h`. It is split into two tiers, with about 30 *tier one* categories, all with multiple sub-categories (*tier two*).  
For example, the Women's dresses section of a Target store would correspond to:
* *tier one:* `tierOneApparelAndAccessories`
* *tier two:* `tierTwoApparelAndAccessoriesWomensDresses`  

Similarly, the Television section of a BestBuy store would correspond to:
* *tier one:* `tierOneConsumerElectronics`
* *tier two:* `tierTwoConsumerElectronicsTelevisions`  

**NOTE:** All *tier two* categories are extensions of their *tier one* category names. Contextual Interest categories are used while sending location information to BVAdvertising, as defined below.

---
### BVAdvertising + User Location

BVAdvertising provides many ways to integrate location data into a shopper's profile.  
All location related methods can be found in `BVLocationEventsHelper.h`, but a couple notes:
* **All location methods have `contextualTier1` and `contextualTier2` parameters. This allows you to send all location->interest mapping information available to BVAdvertising in order to give the shopper the best profile possible.** See `BVContextualInterests.h` for a generated list of Contextual Tier 1 and Tier 2 strings.
* We define methods that correlate strongly to `CLLocationManagerDelegate` methods -- and provide an example usage of CLLocationManager+BVAdvertising inside the `LocationExample` file. 
* We also define methods that correlate strongly to Gimbal Beacon delegate methods, specifically `GMBLPlaceManagerDelegate` and `GMBLBeaconManagerDelegate`. Similarly, we provide an example usage of Gimbal+BVAdvertising in the `GimbalExample` file.  

---