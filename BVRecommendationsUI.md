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
[BVSDKManager sharedManager].staging = YES; // set to NO for production!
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
BVSDKManager.sharedManager().staging = true // Set to false for production!
BVSDKManager.sharedManager().cliendId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().apiKeyShopperAdvertising = "YOUR_API_KEY"
BVSDKManager.sharedManager().setLogLevel(BVLogLevel.Error) // Default level is Error
```

## Set User Information

Once the BVSDK is initialized, you should set an authenticated user for profile matching. Please refer to [BVSDK User Authentication](BVSDK-UserAuthentication) for steps on how to accomplish this. 
>**Note: This is crucial for personalized product recommendations.**


## Add the Recommendations User Interface

Product Recommendations are simply views presented to users. They're shown using the same classes you already use in your storyboards, and can be formatted to match your app's visual design. When a set of product recommendations load, your app will receive a `BVProduct` object that contains its assets, and the app (rather than the SDK) is then responsible for displaying them.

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


### Example usage of `BVProductRecommendationsCollectionView` 




#### Recommendations Carousel  

A recommendations carousel is a horizontally scrolling collection of product recommendations. The product views are customizable to your app, and it is simple to use. Before beginning, ensure that you have successfully created yoru Swift project and configured Cocoapods as detailed in the instructions above. 

When this section of the tutorial is complete, you will have a view that looks something like this:

<p align="center"> [[/img/recs_ui_tutorial/carousel.gif|height=180px]] </p>
<br>
  
1. Add a `BVRecommendationsCarouselView` IBOutlet to `ViewController.swift`:  

      ```swift
      class ViewController: UIViewController {

        @IBOutlet weak var carouselView : BVRecommendationsCarouselView?  
        ...
      ```  

1. Open `Main.storyboard` and drag and drop a `UIView` onto your nib. Set the custom class to `BVRecommendationsCarouselView`, as you can see on the right in this image.  

  Select the UIView...

  <p align="center"> [[/img/recs_ui_tutorial/uiview_nib.png]] </p> 

  ...and drop it on the ViewController.

  <p align="center"> [[/img/recs_ui_tutorial/carousel/add_to_nib.png|height=300px]] </p>  

1. With the Carousel View selected, set the **View** coordinates: width = 600, height = 200, and Y = 75:

  <p align="center"> [[/img/recs_ui_tutorial/carousel/dimensions.png]] </p>  

  Here we just fixed the carousel height to 200, but you could use any height you wish.

1. Connect the `carouselView` IBOutlet to your view.

  <p align="center"> [[/img/recs_ui_tutorial/carousel/connect.png|height=230px]] </p>  

1. Back in `ViewController.swift` set the carousel view `delegate`, and implement the required delegate functions so the file contents look like so:

   ```swift
   import UIKit
   
   class ViewController: UIViewController, BVRecommendationsUIDelegate, BVRecommendationsUIDatasource  {
   
       @IBOutlet weak var carouselView : BVRecommendationsCarouselView?
       
       override func viewDidLoad() {
           super.viewDidLoad()
           
           carouselView?.delegate = self
           carouselView?.datasource = self // setting fires off network call
       }
       
       //MARK: BVRecommendationsUIDelegate
       
       func styleRecommendationsView(recommendationsView: BVRecommendationsSharedView!) {
       }
       
       func didSelectProduct(product: BVProduct!) {
       }
       
       func didFailToLoadWithError(err: NSError!) {   
       }
   }
   ```  

  >  **Tip:** There are optional delegate functions for better integration, as well as a `BVRecommendationsDataSource` to provide extra user preference data.  

1. Add functionality to the delegate callbacks. See the [BVRecommendationsUIDelegate](https://github.com/bazaarvoice/bv-ios-sdk-dev/wiki/BVRecommendationsUI-Tutorial#bvrecommendationsuidelegate) section below.

1. Now run the tutorial application. Provided that you have set the user authentication string, as detailed above, you should see the `ViewController` with the Recommendations Carousel fill with product recommendations!

  <p align="center"> [[/img/recs_ui_tutorial/carousel/carousel_complete.png]] </p> 

### Recommendations Static View

A recommendations static view is a non-scrolling `UIView` that displays a designated number of products. This view fits naturally into a scrollable product page as a piece of native content. Before beginning, ensure that you have completed the sections [on creating a Swift project](#create-the-project) and [initializing the BVSDKManager](#initialize-the-bvsdkmanager).

When implemented as part of this tutorial, you will have a view that looks something like this:

<p align="center"> [[/img/recs_ui_tutorial/static.png|height=400px]] </p>
<br>
  
1. In `ViewController.swift` add a `BVRecommendationsStaticView` IBOutlet:  

      ```swift  
      @IBOutlet weak var staticView : BVRecommendationsStaticView?
      ```  

1. Open `Main.storyboard` and drag and drop a `UIView` onto your nib. Set the custom class to `BVRecommendationsStaticView`, as you can see on the right in this image.  
  
   Select the UIView...

  <p align="center"> [[/img/recs_ui_tutorial/uiview_nib.png]] </p> 

  ...and drop it on the ViewController.

  <p align="center"> [[/img/recs_ui_tutorial/static/add_to_nib.png]] </p>

1. With the Static View selected, set the **View** coordinates: width = 600, height = 300, and Y = 300. We will position this just below the Carousel we previously added.

  <p align="center"> [[/img/recs_ui_tutorial/static/static_cells_frame.png]] </p>

1. Connect the IBOutlet. Select the View Controller in the Storyboard, then in the Connections Inspector, drag from the `staticView` var to the view to connect the outlet.

  <p align="center"> [[/img/recs_ui_tutorial/static/connect.png]] </p>

1. In `ViewController.swift`, set the static view `delegate`, and implement the required delegate functions. Also configure the desired number of recommendations to display. If you implemented both the Carousel and Static Views, your `ViewController` class should look like this:  

   ```swift
   class ViewController: UIViewController, BVRecommendationsUIDelegate  {
    
    @IBOutlet weak var carouselView : BVRecommendationsCarouselView?
    @IBOutlet weak var staticView : BVRecommendationsStaticView?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        carouselView?.delegate = self
        
        staticView?.delegate = self
        staticView?.configureNumberOfRecommendations(2)
    }
    
    //MARK: BVRecommendationsUIDelegate
    
    func styleRecommendationsView(recommendationsView: BVRecommendationsSharedView!) {
    }
    
    func didSelectProduct(product: BVProduct!) {
    }
    
    func didFailToLoadWithError(err: NSError!) {
    }
  }
   ```  

1. Add functionality to the delegate callbacks. See the [BVRecommendationsUIDelegate](https://github.com/bazaarvoice/bv-ios-sdk-dev/wiki/BVRecommendationsUI-Tutorial#bvrecommendationsuidelegate) section below.

At this point run your application again and check that you have the Static Recommenation cells appearing. If you added both the Carousel View and Static View Cells to your tutorial project, your ViewController should look like this:

  <p align="center"> [[/img/recs_ui_tutorial/static/completed_static_cells.png]] </p>

### Recommendations Table View Controller 

The BVRecommendationsUI SDK module also support a Recommendations Table View Controller, providiong out-of-the-box product recommendations browsing to users.  Refer to the `BVProductRecsExample` under the `/Example` folder of this repository for a sample implementation. 

<p align="center"> [[/img/recs_ui_tutorial/table.gif]] </p>

## BVRecommendationsUIDelegate

### Styling the view 

Use the `styleRecommendationsView` function to customize the product view. Below is an example - explore `BVRecommendationsCarouselView.h` for more options. If no custom styling is provided, it still looks good :)  

   ```swift
   func styleRecommendationsView(recommendationsView: BVRecommendationsSharedView!) {
       // style the view

       recommendationsView.priceHidden = true
       recommendationsView.starsColor = UIColor.blueColor()
       recommendationsView.setFontName("ArialMT", boldFontName: "Arial-BoldMT")

   }
   ```

### Responding to user events

Use the `didSelectProduct` function to react to user's tapping on a product  

   ```swift
   func didSelectProduct(product: BVProduct!) {
       // user clicked on a product
   
       // open the product page. Probably want to do this in the app navigation,
       // this example is provided for demonstration
       let url = NSURL(string: product.product_page_url)
       UIApplication.sharedApplication().openURL(url!)
   
   }
   ```

### Responding to errors
Use the `didFailToLoadWithError` function to react to an error.  

   ```swift
   func didFailToLoadWithError(err: NSError!) {
       // handle error
   }
   ```

### Optional functions
There are four more optional delegate functions, that you can use to enhance the user's experience. Check them out in the `BVRecommendationsDelegate.h` file.

## iOS 9 considerations
Many images are hosted via `http` still. iOS 9 will prevent those images from loading, causing product recommendations to look bad. To allow images to load properly, see the instructions provided in [iOS 9 Considerations](iOS-9-Considerations.md).