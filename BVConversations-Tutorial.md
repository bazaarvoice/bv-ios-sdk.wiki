In order to work with the Conversations SDK, please make sure you have met the minimum requirements defined on the [Home Page](Home).

For this tutorial, we'll create a simple Single View based application using Swift 2.0 and XCode 7.1.
We create an Objective-C bridging header to include the proper BVSDK headers and then initialize the BVSDK and make a Conversations API request.

## Contents

1. [Create the Project](#create-the-project)
1. [Initialize the BVSDK](#initialize-the-bvsdk)
1. [Construct the API Request](#construct-the-api-request)

## Create the Project

1. From the XCode menu bar choose **File** > **New Project** > **Single View Application**

   Choose **Next** when after making the selection.

   [[/img/conv_tut_new_project.png]]

1. Next give your project these attributes:

   * **Product Name:** ConversationsTutorial
   * **Language:** Swift

   The other items should be OK to use the defaults.

   [[/img/conv_tut_proj_settings.png]]

1. Once the project is created, close the project and open a terminal to the project location. Run:

   ```
   $ pod init
   ```

   and a file named `Podfile` will be created.

1. Edit the `Podfile` so it looks like this:

	```
	platform :ios, '8.0'
  use_frameworks!

	target 'ConversationsTutorial' do
		pod 'BVSDK'
	end
	```

  > **TIP**: Make sure to add the `use_frameworks!` line to your Podfile! This alleviates the need to add an Objective-C bridging header. If you are using an Objective-C briding hearder in your Swift project please refer to [Apple's documentation on the process](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html#//apple_ref/doc/uid/TP40014216-CH10-ID126).

1. Install the BVSDK with:

   ```
   $ pod install
   ```

1. Open the newly created workspace:

   ```
   $ open ConversationsTutorial.xcworkspace
   ```

   Your XCode project should look like this:

   [[/img/conv_tut_project_created.png]]

## Initialize the BVSDK

Now we are ready to set up our API and client ID and initialize the BVSDK.

1. Add the BVSDK import to `Appdelegate.swift`:

  ```import BVSDK```

  You will need to add this import to any Swift file that references the BVSDK.

1.  Open up `AppDelegate.swift` in XCode and add the following lines to the `didFinishLaunchingWithOptions` function:

  >**TIP:** If you do not have a key yet and just want to get familiar with the SDK you can use a key value of `kuy3zj9pr3n7i0wxajrzj04xo` and a clientId of `apitestcustomer`.

	```swift
	let mgr = BVSDKManager.sharedManager()
    mgr.setLogLevel(BVLogLevel.Verbose)
    mgr.apiKeyConversations = "YOUR_API_KEY"
    mgr.clientId = "YOUR_CLIENT_ID"
    mgr.staging = true
	```

1. Build and run your app to make sure it is error free and loads an empty view.

## Construct the API Request

At this point you should have the BVSDK installed and initialized, so we can now make an API call to the Conversations API.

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

1. Next steps

	In order the get more familiar with the Conversations module APIs, you should become familiar with the `BVGet` and `BVPost` classes which are used to construt all the Conversations API calls. All explore the [Examples](BVSDK-Examples) in the `Examples/` folder of the SDK from this repository.