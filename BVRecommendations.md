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
<p align="center"> [[img/recs_ui_tutorial/customizable_carousel/NewFile.png|height=380px]] </p>
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/DemoCell.png|height=380px]] </p>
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
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/NewFile.png|height=400px]] </p>
<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/DemoViewController.png|height=400px]] </p>
<br> 

2) Add an outlet for the collection view:  
```swift
class DemoViewController: UIViewController {  
    @IBOutlet weak var recommendationsView : BVProductRecommendationsCollectionView!  
}  
```  

3) Add a `UICollectionView` to your nib, and set its class to `BVProductRecommendationsCollectionView`:  

<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/ViewControllerNib.png|height=320px]] </p>
<br> 

4) Hook up the `BVProductRecommendationsCollectionView` to its outlet, `recommendationsView`:

<p align="center"> [[/img/recs_ui_tutorial/customizable_carousel/ViewControllerNibConnection.png|height=490px]] </p>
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
        
        self.recommendationsView.delegate = self
        self.recommendationsView.dataSource = self

        let request = BVRecommendationsRequest(limit: 20)
        self.recommendationsView.loadRequest(request, completionHandler: { (recommendations:[BVProduct]) in
            
            self.recommendations = recommendations
            self.recommendationsView.reloadData()
            
        }) { (error:NSError) in
            // handle error case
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

    // Must set the bvProduct on each cell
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