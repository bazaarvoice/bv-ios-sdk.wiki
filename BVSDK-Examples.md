Each module of the SDK contains one or more sample projects that provide a pre-configured applications with API key and some sample data. The examples are a good way to quicky understand how the BVSDK works with real code.

## Configuring the Examples (with CocoaPods)

1. Make sure that you have installed [Cocoapods](https://cocoapods.org).

2. For each example you must run `pod install` from the Terminal in the folder of the example you want to run.

3. One you have executed `pod install` successfully, you can open the corresponding `<project>.xcworkspace` file with XCode.

4. Select the build target from the project's menu bar:

  [[/img/project_target_selector.png]]

5. Run the project (`⌘+R`).

## Sample Projects

The examples are located in the `/Examples` folder of this repository. The examples are highlighted in the table below:

| Example | Module | Summary |
| ------------ | ------------- | ---------------------------------------------------------- |
| ProductRecommendations | BVRecommendations, BVRecommendationsUI | This examples show how you can get product recommendations for a user and configure the RecommendationsUI user-interface. |
| Advertising | BVAdvertising | The example shows how you can utlize the Bazaarvoice network to provide targeting advertising to your customers. |
| Conversations/BrowsePhotoExample | BVConversations | Illustrates using the Bazaarvoice iOS SDK to query, browse and display ratings and reviews for products. |
| Conversations/KitchenSink | BVConversations | Covers all the baseline method calls and their responses. It’s a good way for developers see the all the requests and responses of the SDK out of the box. |
| Conversations/PhotoUploadExample | BVConversations | Illustrates using the Bazaarvoice iOS SDK to submit a photo-review that includes a user generated photo (camera/gallery), star rating and review text. |



