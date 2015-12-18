## Summary

>**Product Recommendations is currently in BETA! If you would like to participate in the Beta Pilot Program, please contact [Mobile Development at Bazaarvoice](mailto:mobilecoreteam@bazaarvoice.com)**

This page provides a step-by-step tutorial for creating Product Recommendations iOS application in Swift. We will guide you through creating a new Swift project, adding the SDK with Cocoapods, initializing the SDK and finally adding the Recommendation Widgets to your UI.

This tutorial is broken down in the following sections:

1. [Create the Project](#create-the-project) - Create a Swift Single-View application and configure Cocoapods to install the dependencies.
1. [Initialize the BVSDKManager](#initialize-the-bvsdkmanager) - Set up the BVSDK with your customer ID and API key.
1. [Add the Recommendations User Interface](#add-the-recommendations-user-interface)
    - [Recommendations Carousel](#recommendations-carousel)
    - [Recommendations Static View](#recommendations-static-view)
    - [Recommendations TableView Controller](#recommendations-table-view-controller)
1. [BVRecommendationsUIDelegate](#BVRecommendationsUIDelegate) - An overview of the delegate callbacks
    - [Styling the view](#styling-the-view)
    - [Responding to user events](#responding-to-user-events)
    - [Responding to errors](#responding-to-errors)
    - [Optional delegate functions](#optional-functions) 

### Create the Project

1. From the XCode menu bar choose **File** > **New Project** > **Single View Application**

   Choose **Next** after making the selection.

   <p align="center"> [[/img/conv_tut_new_project.png|height=300px]] </p>

1. Give your project these attributes:

   * **Product Name:** RecommendationsTutorial
   * **Language:** Swift

   The other items should be OK to use the defaults. Click **Next**.

   <p align="center"> [[/img/recs_ui_tutorial/project_options.png|height=300px]] </p>

1. Once the project is created, we will setup [CocoaPods](http://cocoapods.org) to be able to install the SDK. If you do not have CocoaPods installed you can follow the [Cocoapods Installation Instructions](https://cocoapods.org/#install).  
Close the project and open a terminal to the project location. Run:

   ```
   $ pod init
   ```

   and a file named `Podfile` will be created.

1. Edit the `Podfile` so it looks like this:

  ```
  platform :ios, '8.0'
  use_frameworks!

  target 'RecommendationsTutorial' do
    pod 'BVSDK/BVRecommendations'
    pod 'BVSDK/BVRecommendationsUI'
  end
  ```
  > **TIP**: Make sure to add the `use_frameworks!` line to your Podfile! This alleviates the need to add an Objective-C bridging header. If you are using an Objective-C briding hearder in your Swift project please refer to [Apple's documentation on the process](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html#//apple_ref/doc/uid/TP40014216-CH10-ID126).

1. Install the BVSDK with:

   ```
   $ pod install
   ```

1. Open the newly created workspace:

   ```
   $ open RecommendationsTutorial.xcworkspace
   ```

   Your XCode project should look like this:

   <p align="center"> [[/img/recs_ui_tutorial/project_created.png]] </p>


## Initialize the BVSDKManager

Now we are ready to set up our API and client ID and initialize the BVSDK.

1. Add the BVSDK import to `Appdelegate.swift`:

  ```import BVSDK```

  You will need to add this import to any Swift file that references the BVSDK.

1.  Open up `AppDelegate.swift` in XCode and add the following lines to the `didFinishLaunchingWithOptions` function:

  > **Tip:** If you do not have a key yet and just want to get familiar with the SDK you can use a key value of `4qhps77enfpw3kghuu8wendy` and a clientId of `apitestcustomer`. 

  ```swift
  let mgr = BVSDKManager.sharedManager()
  mgr.setLogLevel(BVLogLevel.Verbose)
  mgr.apiKeyShopperAdvertising = "YOUR_API_KEY"
  mgr.clientId = "YOUR_CLIENT_ID"
  mgr.staging = false
  ```

1. Set user info

  Once the BVRecommendations module is initialized, you can also set an authenticated user for profile matching. Please refer to [BVSDK User Authentication](BVSDK-UserAuthentication) for steps on how to accomplish this.

  This step is required if you want to be able to server targeted, personalized product recommendations to your customers. 

1. Edit `Info.plist` and add the `NSAppTransportSecurity` key described in [iOS 9 Considerations](iOS-9-Considerations.md).

  A lot of the product images and served over `http` so for this example we just allow all non-secured connections.

At this point you should be able to build and run your app without errors. We just have an empty, white, ViewController right now so in the next steps we will add some recommedations UI!

## Add the Recommendations User Interface

BVSDK provides three easy-to-use views for product recommendations. Each section below details how to implement them.  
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
   
   class ViewController: UIViewController, BVRecommendationsUIDelegate  {
   
       @IBOutlet weak var carouselView : BVRecommendationsCarouselView?
       
       override func viewDidLoad() {
           super.viewDidLoad()
           
           carouselView?.delegate = self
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