## Does the BVSDK Use IDFA?

Yes, the IDFA is used for both the BVAdvertising and BVRecommendations modules. The BVSDK will check if the user has "Limit Ad Tracking" enabled, and respects it if enabled.

Any applications using the BVAdvertising or BVRecommendations modules will need to submit their applications via iTunes Connect letting Apple know that IDFA is using for targeted advertising.

## Migration from older versions

#### Updating from BVSDK V2

BVSDK V2 is included in this SDK, largely unchanged, as the Conversations module. To upgrade from BVSDK V2 to BVSDK V3:  

Update your pods by running `pod install`.  
Modify your import statements:  
   ```objective-c  
   #import <BVSDK/BVSDK.h>  
   ```   
The SDK initialization inside your `AppDelegate.m` file should be changed to look as follows:
   ```objective-c
   [BVSDKManager sharedManager].staging = YES; // set to NO for production!
   [BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
   [BVSDKManager sharedManager].apiKeyConversations = @"YOUR_CONVERSATIONS_API_KEY";
   [[BVSDKManager sharedManager] setLogLevel:BVLogLevelError]; // Default is BVLogLevelError
   ```
See the Conversations module guide for more information, if needed.

#### Upgrading from previous versions of the BVSDK using the `BVSDK.framework`

If you have a previous version of the BVSDK in your project, chances are you have `BVSDK.framework` in your project. Updating should be smooth and quick - simply delete BVSDK.framework and follow installation instructions below. All existing functionality should remain unchanged - so just follow the installation instructions below to get the updated SDK with proper 64-bit support and various bug fixes and improvements.