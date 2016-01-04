## Summary

The BVAdvertising module allows use of Bazaarvoice's powerful shopper segment data with Google Mobile Ads. The BVAdvertising is architected so that you can use all aspects of the [DFP (Doubleclick For Publishers) SDK](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/quick-start) easily, with Bazaarvoice's shopper segment functionality built in.

>**NOTE:** iOS 9 introduced **App Transport Security**, which may negatively affect BVAdvertising. Please see [[iOS-9-Considerations]] for more details.  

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
[[BVSDKManager sharedManager] setLogLevel:BVLogLevelError]; // Default is BVLogLevelError
```

**Swift**

Add the following to your Objective-C bridging header:

```objective-c
#import <BVSDK/BVSDK.h>
#import <BVSDK/BVAdvertising.h>
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
BVSDKManager.sharedManager().staging = true // Set to false for production!
BVSDKManager.sharedManager().cliendId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyShopperAdvertising = "YOUR_API_KEY"
BVSDKManager.sharedManager().setLogLevel(BVLogLevel.Error) // Default level is Error
```

---

### Set User Information

Once a user is authenticated inside your user login workflow, set user information inside the `BVSDKManager sharedManager` object. 

>**NOTE:** The userAuthString created with [your existing Bazaarvoice implementation logic](http://knowledge.bazaarvoice.com/wp-content/conversations/en_US/KB/Default.htm#Authentication/Site_authentication/Tech_integration_site_auth.htm%23Generate) needs to be given to the `BVSDKManager sharedManager` object. However, the steps to encrypt your userAuthString are still applicable even if you are not a Conversations client.
  
#### Example Authentication String - for testing purposes

If you don't have an authorization token set up yet, please refer to the example in [User Authentication Token](BVSDK-UserAuthentication)

---
## Google Mobile Ads
Google Mobile Ads SDK is included within this sdk. BVAdvertising subclasses Google's various classes to provide correct user personalization, while still leaving all of Google Mobile Ads SDK power in your hands.  
Full details on implementing Google Mobile Ads in iOS can be found [here](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/quick-start).
### Targeted Ads
Targeted ads must be setup in Doubleclick For Publishers (DFP). Contact Bazaarvoice about setting up targeted ads in DFP. Replace the `adUnitId`'s below with the `adUnitId` provided to you.

##### Serving Native Ads with BVAdvertising
See [DFP's documentation on implementing native ads](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/native) which explains the entire process in detail. It is very important to follow DFP's implementation guide to properly implement native ads.  
During implementation, use `BVTargetedAdLoader` and `BVTargetedRequest` instead of using `GADAdLoader` and `DFPRequest`.  

A working example is provided in the example project (`NativeDemoViewController.m`) and summarized below:

```objective-c
#import <BVSDK/BVAdvertising.h>
// . . .
@interface NativeDemoViewController()<GADNativeContentAdLoaderDelegate>
// . . .
@property BVTargetedAdLoader* adLoader;
// . . .
self.adLoader = [[BVTargetedAdLoader alloc]
                    initWithAdUnitID:@"/6499/example/native" //Test adUnitId. Replace with your targeted adUnitId.
                    rootViewController:self
                    adTypes:@[ kGADAdLoaderAdTypeNativeContent ] 
                    options:nil];
        /* possibly any combination of : kGADAdLoaderAdTypeNativeContent, kGADAdLoaderAdTypeNativeCustomTemplate, kGADAdLoaderAdTypeNativeAppInstall */
    
    [self.adLoader setDelegate:self];
    BVTargetedRequest* request = [self.adLoader getTargetedRequest];
    [self.adLoader loadRequest:request];
// . . .
#pragma mark - GADNativeContentAdLoaderDelegate
- (void)adLoader:(GADAdLoader *)adLoader didReceiveNativeContentAd:(GADNativeContentAd *)nativeContentAd {
    [self showAd:nativeContentAd];
}
```
##### Serving Banner Ads with BVAdvertising
See [DFP's documentation on implementing Banner Ads](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/quick-start#your_first_banner_request) which fully explains the process. It is very important to follow DFP's implementation guide to properly implement banner ads.  
During implementation, use `BVTargetedBannerView` instead of using `DFPBannerView`.  

A working example is provided in the example project (`BannerDemoViewController.m`).

##### Serving Interstitial Ads with BVAdvertising
See [DFP's documentation on Interstitial Ads](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/interstitial) which explains the entire process of creating an interstitial ad. It is very important to follow DFP's implementation guide to properly implement interstitial ads.  
During implementation, use `BVTargetingInterstitial` instead of using `DFPInterstitial`.  

A working example is provided in the example project (`InterstitialDemo.m`).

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