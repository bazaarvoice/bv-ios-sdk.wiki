## Summary

>**Product Recommendations UI is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**.

The BVRecommendationsUI component provides fully customizable views you can easily add to your iOS project. Installation and configuration instructions are given below. Or, if you just want to dig into the code, see the product recommendations example under `/Example/BVProductRecsExample`. 

## Install the SDK
1. Add the following line to your `Podfile`:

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
[BVSDKManager sharedManager].staging = NO;
[BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
[BVSDKManager sharedManager].apiKeyShopperAdvertising = @"YOUR_API_KEY";
[[BVSDKManager sharedManager] setLogLevel:BVLogLevelError]; // Default is BVLogLevelError
```

### Swift

Add the following import statement to your `AppDelegate`:

```swift
import BVSDK
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
BVSDKManager.sharedManager().staging = false
BVSDKManager.sharedManager().clientId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyShopperAdvertising = "YOUR_API_KEY"
BVSDKManager.sharedManager().setLogLevel(BVLogLevel.Error) // Default level is Error
```

## Set User Information

Once the BVSDK is initialized, you should set an authenticated user for profile matching. Please refer to [BVSDK User Authentication](BVSDK-UserAuthentication) for steps on how to accomplish this. 
>**Note: This is crucial for personalized product recommendations.**


## Add the Recommendations User Interface

Product Recommendations are simply views presented to users. They're shown using the same classes you already use in your storyboards, and can be formatted to match your app's visual design. When a set of product recommendations load, your app will receive an array of `BVProduct` objects that contains its assets, and the app (rather than the SDK) is then responsible for displaying each `BVProduct` object.

### Built-in views

BVSDK provides the following view containers to show multiple product recommendations:  
* `BVProductRecommendationsCollectionView`  
* `BVProductRecommendationsTableView`  
* `BVProductRecommendationsContainer`  

These classes should be used as the base view for the container you show your product recommendations in.  
BVSDK also provides the following view objects to show a single product recommendation:  
* `BVRecommendationCollectionViewCell`  
* `BVRecommendationTableViewCell`  
* `BVProductRecommendationView`  

Similarly, these classes should be used as the base class of the view you show the product recommendation in.  


### Example usage

>**NOTE:** This following code samples are in Swift 2.0.

Let's run through an example implementation of `BVProductRecommendationsCollectionView`. Following this example will produce a scrollable view of product recommendations, as shown below:  

<p align="center"> [[/img/recs_ui_tutorial/carousel.gif|height=180px]] </p>
<br>  

##### First, we create a `BVRecommendationCollectionViewCell`  
1) Create a collectionViewCell:  
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/NewFile.png]] </p>
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/DemoCell.png]] </p>
<br>  

2) Set its superclass as `BVRecommendationCollectionViewCell` in the `DemoCell.swift` file, and add appropriate view outlets:  
```swift
class DemoCell: BVRecommendationCollectionViewCell {

    @IBOutlet weak var productName : UILabel!
    @IBOutlet weak var price : UILabel!
    @IBOutlet weak var numReview : UILabel!
    @IBOutlet weak var rating : UILabel!
    @IBOutlet weak var productImageView : UIImageView!
    @IBOutlet weak var starRating : HCSStarRatingView!

}
```

>**TIP**: The `DemoCell` outlets above are suggestions for how to build a custom cell. These outlets map efficiently to each `BVProduct` data object. However, these outlets are not required and you can configure your cell any way you like!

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
