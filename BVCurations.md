## Summary

>**NOTE! Using the Curations BVSDK module requires you have your client id, API key and feed groups ready. If you need assistance please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**.

The Curations module provides a fully customizable UICollectionView you can easily add to your iOS project. Installation and configuration instructions are given below. Or, if you just want to dig into the code, see the Curations example project under `/Example/Curations`. 

## Install the SDK
1. Add the following line to your `Podfile`:

    ```ruby
    pod 'BVSDK'
    pod 'BVSDK/BVCurations'
    pod 'SDWebImage'
    ```

We'll use the `SDWebImage` pod to asynchronously download and cache images.

  > **TIP**: If using Swift, make sure to add the `use_frameworks!` line to your Podfile! This alleviates the need to add an Objective-C bridging header. If you are using an Objective-C briding hearder in your Swift project please refer to [Apple's documentation on the process](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html#//apple_ref/doc/uid/TP40014216-CH10-ID126).

1. Install the BVSDK with:

   ```ruby
   $ pod install
   ```

Then you can open the corresponding .xcworkspace file CocoaPods has created.

## Configure the Curations Module:

### Objective-C

Include the following headers in your project:

```objective-c
#include <BVSDK/BVCurations.h>
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
TODO.....
```

### Swift

Add the following import statement to your `AppDelegate`:

```swift
import BVSDK
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
  let mgr = BVSDKManager.sharedManager()
  mgr.setLogLevel(BVLogLevel.Error)
  mgr.staging = true;  // Set to false for release!
  mgr.apiKeyCurations = "YOUR_API_KEY"
  mgr.clientId = "YOUR_CLIENT_ID"
```

## Add the Curations User Interface

The BVCurations module provides a subclass of a UICollectionView to post your Curations feed in: `BVCurationsCollectionView`. You will subclass `BVCurationsCollectionViewCell` to host each `BVCurationsFeedItem` object a the `BVCurationsCollectionView`.

Using the UI views provided by the BVSDK provide you with all the analytics events necessary for calculating end-user interactions and ROI reporting. Also, because of the flexibility that UICollectionView provides, you can build your display your feed any any grid and flow style you like.

### Example usage

>**NOTE:** This following code samples are in Swift 2.0. This demo presumes you have an empty view controller and the BVCurations module successfully installed an initialized as described above.

The following example will produce a scrollable grid of a Curations feed, similar to the one below:  

<p align="center"> [[/img/curations/curations_tutorial_complete.png|height=320px|width=480]] </p>

##### First, we will create a subclass of `BVCurationsCollectionViewCell` 
 
1) Create a `BVCurationsCollectionViewCell`:  

Choose **File > New > File** and select an iOS, CocoaTouch Class:

<p align="center"> [[/img/curations/curations_cocoa_touch.png]] </p>
<br>  

Call the class **DemoCollectionViewCell** and subclass from **BVCurationsCollectionViewCell**:

<p align="center"> [[/img/curations/curations_demo_cell.png]] </p>
<br> 


2) With your `DemoCollectionViewCell.swift` subclassed from `BVCurationsCollectionViewCell.swift` file, add a UIImageView outlet called `feedImageView`.

We'll add a `didSet` override to configure the UI when the `feedItem` variable is set. 

Your `DemoCollectionViewCell` should look like the code sample below:

```swift
import UIKit
import BVSDK
import SDWebImage

class DemoCollectionViewCell: BVCurationsCollectionViewCell {
    
    @IBOutlet weak var feedImageView: UIImageView!
    
    override var feedItem : BVCurationsFeedItem? {
        
        didSet {
            
            let photo : BVCurationsPhoto = self.feedItem!.photos.first!;
            let imageUrl : NSURL = NSURL(string:photo.imageServiceUrl)!
            self.feedImageView.sd_setImageWithURL(imageUrl)
            
        }
        
    }
    
}
```

>**TIP**: The `DemoCollectionViewCell` is a minimal UI set up for a `BVCurationsFeedItem` object. You can add any other UI elements you want to the view heirarchy.

##### Create the User Interface

3) Select **File > New > File** and select iOS, View:

<p align="center"> [[/img/curations/source_view.png]] </p>
<br> 

4) Now that you have a .xib created you need to:

  * Add a `UICollectionViewCell` and set its dimensions to 250x250
  * Delete the existing `UIView` in .xib, we do not need that.

<p align="center"> [[/img/curations/add_cell_nib.png]] </p>
<br> 

5) Now we can add in a `UIImageView` to the .xib. Set its **Height** and **Width** to 250, and set the **x** and **y** position to 0. Then using the pin tool, pin all sides to the parent container:

<p align="center"> [[/img/curations/cell_add_imageview.png]] </p>
<br> 

6) Finally, set the **Custom Class* of the .xib to be `DemoCollectionViewCell`:

<p align="center"> [[/img/curations/custom_class.png]] </p>
<br> 

.........
3) In `DemoCell.xib`, add and position your views and hook up your outlets:  
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/DemoCellNib.png]] </p>
<br>  

##### Next, we want to create a `BVProductRecommendationsCollectionView`. 

1) Create a `UIViewController`:  
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/NewFile.png]] </p>
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/DemoViewController.png]] </p>
<br> 

2) Add an outlet for the collection view:  
```swift
    class DemoViewController: UIViewController {  
        @IBOutlet weak var recommendationsView : BVProductRecommendationsCollectionView!  
    }  
```  

3) Add a `UICollectionView` to your nib, and set its class to `BVProductRecommendationsCollectionView`:  

<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/ViewControllerNib.png]] </p>
<br> 

4) Hook up the `BVProductRecommendationsCollectionView` to its outlet, `recommendationsView`:

<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/ViewControllerNibConnection.png]] </p>
<br> 

##### Next, let's grab some product recommendations for this user:
1) Fetch product recommendations, and store them in a variable for later use. We also want to set up our `recommendationsView` delegate and datasource, and register the nib we created earlier.
```swift
class DemoViewController: UIViewController, UICollectionViewDelegate, UICollectionViewDataSource {
    
    @IBOutlet weak var recommendationsView : BVProductRecommendationsCollectionView!
    
    var recommendations : [BVProduct] = []

    override func viewDidLoad() {
        super.viewDidLoad()
        
        recommendationsView.registerNib(UINib(nibName: "DemoCell", bundle: nil), forCellWithReuseIdentifier: "DemoCellIdentifier")
        
        recommendationsView.delegate = self
        recommendationsView.dataSource = self
        
        recommendationsView.profile = BVGetShopperProfile()
        recommendationsView.profile.fetchProductRecommendations(20) { (profile:BVShopperProfile?, error:NSError?) -> Void in
            
            if error == nil {
                self.recommendations = profile?.recommendations as! [BVProduct]
                self.recommendationsView.reloadData()
            }
            else { 
                // Handle error appropriately
            }
            
        }
    }
}
```
2) Create and fill out `collectionView:numberOfItemsInSection:`:  
```swift
    func collectionView(collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return self.recommendations.count ?? 0
    }
```
3) Create a fill out `collectionView:cellForItemAtIndexPath:`:

>**NOTE:** The image loading is done with [`SDWebImage`](https://github.com/rs/SDWebImage).

```swift
func collectionView(collectionView: UICollectionView, cellForItemAtIndexPath indexPath: NSIndexPath) -> UICollectionViewCell {
    
    let cell = collectionView.dequeueReusableCellWithReuseIdentifier("DemoCellIdentifier", forIndexPath: indexPath) as! DemoCell
    
    let product = recommendations[indexPath.row]
    let imageUrl = NSURL(string: product.imageURL)

    // Must set the byProduct on each cell
    cell.bvProduct = product
    
    cell.productName.text = product.productName
    cell.rating.text = "\(product.averageRating ?? 0)"
    cell.numReview.text = "(\(product.numReviews ?? 0) reviews)"
    cell.productImageView?.sd_setImageWithURL(imageUrl)
    
    return cell;
}
```
##### Run it!
The app should populate the collection view with product recommendations. Some styling will be needed to look good, however :smile: 

## iOS 9 considerations
Many product images are hosted via `http` still. iOS 9 will prevent those images from loading, causing product recommendations to look bad. To allow images to load properly, see the instructions provided in [iOS 9 Considerations](iOS-9-Considerations.md).
