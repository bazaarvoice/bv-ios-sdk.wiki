<iframe src="https://appetize.io/embed/982td94xbw5zkqwt87ng4vgmxm?device=iphone6&scale=100&autoplay=true&orientation=portrait&deviceColor=black" width="416px" height="870px" frameborder="0" scrolling="no"></iframe>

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

Then you can open the corresponding `.xcworkspace` file CocoaPods has created.

## Configure the Curations Module:

### Objective-C

Include the following headers in your project:

```objective-c
#include <BVSDK/BVCurations.h>
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
	[[BVSDKManager sharedManager] setApiKeyCurations:@"YOUR_API_KEY"];
    [[BVSDKManager sharedManager] setClientId:@"YOUR_CLIENT_ID"];
    [[BVSDKManager sharedManager] setStaging:YES];  // Set to NO for production!
    [[BVSDKManager sharedManager] setLogLevel:BVLogLevelError];
```

### Swift

Add the following import statement to your `AppDelegate` and any Swift files that reference the BVSDK:

```swift
import BVSDK
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function. Make sure to add your own API key and client ID!

```swift
  let mgr = BVSDKManager.sharedManager()
  mgr.setLogLevel(BVLogLevel.Error) // Set to Verbose to view all the API calls. Make sure to set to Error for release!
  mgr.staging = true;  // Set to false for release!
  mgr.apiKeyCurations = "YOUR_API_KEY"
  mgr.clientId = "YOUR_CLIENT_ID"
```

## Add the Curations User Interface

The **BVCurations** module provides a `BVCurationsCollectionView` which hosts the display data from the Curations REST API. In general all you need to to is subclass a `BVCurationsCollectionViewCell` with your own implementation and .xib and then add the content to the `BVCurationsCollectionView` via the `UICollectionViewDataSource` protocol messages like you would any UICollectionView type.

Using the UI views provided by the BVSDK provide you with all the analytics events necessary for calculating end-user interactions and ROI reporting. Also, because of the flexibility that UICollectionView provides, you can build your display your feed any any grid and flow style you like.

### Example Usage

>**NOTE:** This following code samples are in Swift 2.0. This demo presumes you have an empty `ViewController.swift` file and the BVCurations module successfully installed an initialized as described above.

The following example will produce a scrollable grid with a Curations feed, similar to the one below:  

<p align="center"> [[/img/curations/curations_tutorial_complete.png|height=320px|width=480]] </p>

##### First, we will create a subclass of `BVCurationsCollectionViewCell` 
 
1) Create a `BVCurationsCollectionViewCell`:  

Choose **File > New > File** and select an iOS, CocoaTouch Class:

<p align="center"> [[/img/curations/curations_cocoa_touch.png]] </p>
<br>  

Call the class **DemoCollectionViewCell** and subclass from **BVCurationsCollectionViewCell**:

<p align="center"> [[/img/curations/curations_demo_cell.png]] </p>
<br> 


2) With your `DemoCollectionViewCell.swift` subclassed from `BVCurationsCollectionViewCell.swift` file, add a `UIImageView` outlet called `feedImageView`.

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

>**TIP**: The `DemoCollectionViewCell` above is a minimal UI set up for a `BVCurationsFeedItem` object. You can add any other UI elements you want to the view heirarchy.

##### Create the User Interface

3) Select **File > New > File** and select iOS, View:

<p align="center"> [[/img/curations/source_view.png]] </p>
<br> 

4) Now that you have a .xib created you need to:

  * Add a `UICollectionViewCell` and set its **Height** and **Width** to 250
  * Delete the existing `UIView` in .xib, we do not need that.

<p align="center"> [[/img/curations/add_cell_nib.png]] </p>
<br> 

5) Now we can add in a `UIImageView` to the .xib. Set its **Height** and **Width** to 250, and set the **x** and **y** position to 0. Then using the pin tool, pin all sides to the parent container:

<p align="center"> [[/img/curations/cell_add_imageview.png]] </p>
<br> 

6) Now set the **Custom Class** of the .xib to be `DemoCollectionViewCell`:

<p align="center"> [[/img/curations/custom_class.png]] </p>
<br> 

7) Now we have to connect the `UIImageView` outlet for the `feedImageView` from the .xib to the source file. Select the **Assistant Editor** and connect the outlet:

<p align="center"> [[/img/curations/connect_cell_outlet.png]] </p>
<br> 

8) Finally, set the **Reuse Identifer** in the cell to **DemoCell**

<p align="center"> [[/img/curations/cell_reuse_identifier.png]] </p>
<br> 

##### Add the UICollectionView to your ViewController. 

1) Presuming you created a project from scratch, open the **View Controller** scene in your `Main.storyboard` file. Then, drag and drop a `UICollectionView` object onto the View Controller.

<p align="center"> [[/img/curations/add_collection_view.png]] </p>
<br> 

2) Now make the `UICollectionView` you just added full screen, and Pin the edges to the parent container on all 4 sides:

<p align="center"> [[/img/curations/collection_view_full_screen.png]] </p>
<br> 

3) Set the **Custom Class** to `BVCurationsCollectionView`:

<p align="center"> [[/img/curations/collection_view_custom_class.png]] </p>
<br> 

4) Now with the **Assistant Editor** displaying the ViewController source, connect the `BVCurationsCollectionView` to the source code:

<p align="center"> [[/img/curations/collection_view_outlet.png]] </p>
<br> 

Name the outlet `curationsCollectionView`

<p align="center"> [[/img/curations/collection_view_outlet_name.png]] </p>
<br> 


#### Put it all together in the ViewController. 

Once you have `BVCurationsCollectionView` set up and the `BVCurationsCollectionViewCell` source and .xib file ready, all you need to do is hook them up in your ViewController. The ViewController below exemplifies what a very minimal configuration would look like to draw a feed from the Curations REST API and handle a tap event on an item. Since `BVCurationsCollectionView` is fundamentally configurable as a `UICollectionView` you can embed them anywhere it makes sense in your application's UX.

The completed `ViewController.swift` so you can see the full detail. 


```swift
import UIKit
import BVSDK

class ViewController: UIViewController, UICollectionViewDataSource, UICollectionViewDelegate {
    
    @IBOutlet weak var curationsCollectionView: BVCurationsCollectionView!
    
    var curationsFeedItems:[BVCurationsFeedItem]?
    var feedParams : BVCurationsFeedParams?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        
        self.curationsCollectionView.registerNib(UINib(nibName: "DemoCollectionViewCell", bundle: nil), forCellWithReuseIdentifier: "DemoCell")
        
        self.curationsCollectionView.delegate = self;
        self.curationsCollectionView.dataSource = self;
        
        let groups = ["__all__"]
        self.feedParams = BVCurationsFeedParams(groups: groups)
        self.feedParams?.limit = 40
        self.feedParams?.hasPhoto = true
        self.feedParams?.withProductData = true
        
        self.curationsCollectionView.loadFeedWithRequest(feedParams, completionHandler: { (feedItems) -> Void in
            // completion
            // closure from request returned on main thread
            
            self.curationsFeedItems = feedItems as? [BVCurationsFeedItem]
            self.curationsCollectionView.reloadData()
            
            }) { (error) -> Void in
                // error
                
                print("ERROR: Curations feed could not be retrieved. Error: " + error.localizedDescription)
        }
    }
    
    override func viewWillLayoutSubviews() {
        
        super.viewWillLayoutSubviews()
        
        let layout = (curationsCollectionView.collectionViewLayout) as! UICollectionViewFlowLayout
        layout.itemSize = CGSizeMake(curationsCollectionView.bounds.height, curationsCollectionView.bounds.height)
        
        layout.scrollDirection = UICollectionViewScrollDirection.Vertical
        layout.itemSize = CGSizeMake(curationsCollectionView.bounds.width / 2, curationsCollectionView.bounds.width / 2)
        
        layout.minimumInteritemSpacing = 0
        layout.minimumLineSpacing = 0
    }
    
    
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
    
    // MARK: UICollectionViewDatasource
    
    func collectionView(collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        
        return self.curationsFeedItems?.count ?? 0
        
    }
    
    func collectionView(collectionView: UICollectionView, cellForItemAtIndexPath indexPath: NSIndexPath) -> UICollectionViewCell {
        
        let cell = collectionView.dequeueReusableCellWithReuseIdentifier("DemoCell", forIndexPath: indexPath) as! DemoCollectionViewCell
        
        let feedItem : BVCurationsFeedItem = self.curationsFeedItems![indexPath.row]
        
        cell.feedItem = feedItem;
        
        return cell
    }
    
    // MARK: UICollectionViewDelegate
    
    func collectionView(collectionView: UICollectionView, didSelectItemAtIndexPath indexPath: NSIndexPath) {
        
        let feedItem : BVCurationsFeedItem = curationsFeedItems![indexPath.row]
        
        print("Selected: " + feedItem.description)
        
    }
}
```

##### Run it!
The app should populate the collection view with product recommendations. Some styling will be needed to look good, however :smile: 

<p align="center"> [[/img/curations/final_project.png]] </p>
<br> 

## iOS 9 considerations
Many product images are hosted via `http` still. iOS 9 will prevent those images from loading, causing product recommendations to look bad. To allow images to load properly, see the instructions provided in [iOS 9 Considerations](iOS-9-Considerations.md).
