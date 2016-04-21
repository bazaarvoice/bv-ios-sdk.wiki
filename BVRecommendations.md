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
[BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
[BVSDKManager sharedManager].apiKeyShopperAdvertising = @"YOUR_API_KEY";
[BVSDKManager sharedManager].staging = YES; // set to NO for production!
```

### Swift

> Note: this is not necessary for Swift project that include the SDK via the Objective-C Bridging Header.  

```swift
import BVSDK
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
BVSDKManager.sharedManager().clientId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyShopperAdvertising = "YOUR_API_KEY"
BVSDKManager.sharedManager().staging = true // Set to false for production!
```

### Set User Information

Once a user is authenticated inside your user login workflow, set user information inside the `BVSDKManager sharedManager` object. 

>**NOTE:** The userAuthString created with [your existing Bazaarvoice implementation logic](http://knowledge.bazaarvoice.com/wp-content/conversations/en_US/KB/Default.htm#Authentication/Site_authentication/Tech_integration_site_auth.htm%23Generate) needs to be given to the `BVSDKManager sharedManager` object. However, the steps to encrypt your userAuthString are still applicable even if you are not a Conversations client.
  
#### Example Authentication String - for testing purposes

If you don't have an authorization token set up yet, please refer to the example in [User Authentication Token](BVSDK-UserAuthentication)

## Get and display product recommendations
Getting recommendations is handled by the SDK. Displaying them is left to the user, to allow full view customization.  
Getting recommendations is easy:  
1) Create a recommendations container view, to show one or more product recommendations in. You can use `BVProductRecommendationsCollectionView`, `BVProductRecommendationsTableView`, or `BVProductRecommendationsContainer`.  

2) Load the recommendations by creating a `BVRecommendationsRequest` object, and calling `loadRequest` on your container view.
```swift
let request = BVRecommendationsRequest(limit: 20)
self.carouselView.loadRequest(request, completionHandler: { (recommendations:[BVProduct]) in
    
    self.recommendations = recommendations
    self.carouselView.reloadData()
    
}) { (error:NSError) in
    
    // handle error case
    
}
```
3) Display the recommendations. A `BVRecommendationsCollectionView` is used below, showing the delegates and datasources, as well as displaying with our custom cell (subclassed from `BVRecommendationsCollectionViewCell`:
```swift
import UIKit
import BVSDK

class DemoCarouselViewController: UIViewController, UICollectionViewDataSource, UICollectionViewDelegate {
    
    var recommendations:[BVProduct]?
    @IBOutlet weak var carouselView : BVProductRecommendationsCollectionView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        carouselView.dataSource = self
        carouselView.delegate = self
        
        carouselView.registerNib(UINib(nibName: "DemoCarouselCollectionViewCell", bundle: nil), forCellWithReuseIdentifier: "DemoCarouselCollectionViewCell")
        
        self.loadRecommendations()

    }
    
    func loadRecommendations() {
        
        let request = BVRecommendationsRequest(limit: 20)
        self.carouselView.loadRequest(request, completionHandler: { (recommendations:[BVProduct]) in

            self.recommendations = recommendations
            self.carouselView.reloadData()

        }) { (error:NSError) in
            // handle error case   
        }
    }
    
    func collectionView(collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return self.recommendations?.count ?? 0
    }
    
    func collectionView(collectionView: UICollectionView, cellForItemAtIndexPath indexPath: NSIndexPath) -> UICollectionViewCell {
        
        let cell = collectionView.dequeueReusableCellWithReuseIdentifier("DemoCarouselCollectionViewCell", forIndexPath: indexPath) as! DemoCarouselCollectionViewCell
        
        cell.bvProduct = self.recommendations![indexPath.row]
        
        return cell   
    }
}
```
---
Similarly, `BVProductRecommendationsTableView` allows you to display product recommendations in a UITableView.  
`BVProductRecommendationsContainer` is also available, to fit obscure display needs. For example, a non-scrolling list of  3 product recommendations can be displayed by:  
* Creating a `BVProductRecommendationContainer` view and add it to your view controller
* Creating 3 `BVProductRecommendationsView` objects and add them to your container view