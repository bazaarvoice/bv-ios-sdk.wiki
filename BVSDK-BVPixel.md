# What is it?
The BV Pixel tells Bazaarvoice when a customer converts in your iOS app. There are two types of BV Pixel tags:

* Generic (non-commerce) conversion tags capture events such as newsletter signups, product registration, downloads of a PDF, and requests for more information about a product or service. You can generate ROI reports related to key performance indicators.

* Transaction conversion tags capture purchase data -- when a customer buys a product. The data captured might include SKUs, email addresses, and postal addresses. You can generate ROI reports tied to revenue.
After you install the BV Pixel, you can use this measurement dashboard to generate reports that show how users are interacting in your iOS app, and to understand the value of your implementation.

# Why is it important?
After you implement the BV Pixel in your iOS app, you can enable other useful features besides reporting. The maintenance-free post-interaction email feature is key to increasing the volume of your user-generated content. In addition, with the BV Pixel you can run A/B tests to evaluate best practices in your iOS app, live, before you implement them for all customers. You must install the BV Pixel before you can use these indispensable features.

# How do I get started?

### Install BVSDK: 
Simply add the following lines to your Podfile (if not already there):
```ruby
pod 'BVSDK'
```
and run `$ pod install` to install the SDK.  
  
Not using Cocoapods? Using Swift? See [[BVSDK-Installation]] for more information.

### Configure the BVSDK: 

**Objective-C**

Include the following header in your project:

```objective-c
#import <BVSDK/BVSDK.h>
```
Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```objective-c
[BVSDKManager sharedManager].staging = YES; // set to NO for production!
[BVSDKManager sharedManager].clientId = @"YOUR_CLIENT_ID";
[[BVSDKManager sharedManager] setLogLevel:BVLogLevelError]; // Default is BVLogLevelError
```

**Swift**

Add the following to your Objective-C bridging header:

```objective-c
#import <BVSDK/BVSDK.h>
```

Or if you are building with frameworks, just add the following to your .swift file:

```swift
#import BVSDK
```

Then add the following to your AppDelegate's `didFinishLaunchingWithOptions` function.

```swift
BVSDKManager.sharedManager().staging = true // Set to false for production!
BVSDKManager.sharedManager().cliendId = "YOUR_CLIENT_ID"
BVSDKManager.sharedManager().setLogLevel(BVLogLevel.AnalyticsOnly) // Default level is Error. Set to .AnalyticsOnly to trace events.
```

### Using BV Pixel to track transaction conversions: 

**Objective-C**

```objective-c

/*
  Construct an array of BVTransactionItem based on the transaction. 
  Sku is required but the more parameters provided the better
*/

BVTransactionItem *firstItem = [[BVTransactionItem alloc]init:@"123"
                                                         name:@"cat food"
                                                     category:@"pets"
                                                        price:10.99
                                                     quantity:1
                                                     imageUrl:@"http://example.com/catfood.jpg"];
BVTransactionItem *secondItem = [[BVTransactionItem alloc]init:@"321"
                                                          name:@"dog food"
                                                      category:@"pets"
                                                         price:14.99
                                                      quantity:1
                                                      imageUrl:@"http://example.com/dogfood.jpg"];
    
NSArray *transactionItems = @[firstItem, secondItem];
    
/*
  Construct a BVTransaction 
  OrderId, orderTotal, and orderItems are required
  You may include any other key value params you'd like
  BVTransaction also has convenience setters for commonly used params
*/

BVTransaction *transaction = [[BVTransaction alloc]init:@"order id"
                                             orderTotal:33.11
                                             orderItems:transactionItems
                                         andOtherParams:@{@"state": @"TX", @"email": @"some.one@domain.com"}];
    
transaction.shipping = 4.99;
transaction.tax = 2.14;

/*
  Use the BVPixel to track the Conversion Transaction Event
*/

[BVPixel trackConversionTransaction:transaction];
```
**Swift**

```swift

/*
  Construct an array of BVTransactionItem based on the transaction. 
  Sku is required but the more parameters provided the better
*/
 
let firstItem = BVTransactionItem(sku:"123", 
                                  name: "cat food", 
                                  category: "pets", 
                                  price: 10.99, 
                                  quantity: 1, 
                                  imageUrl: "http://example.com/catfood.jpg")
let secondItem = BVTransactionItem("321", 
                                  name: "dog food", 
                                  category: "pets", 
                                  price: 14.99, 
                                  quantity: 1, 
                                  imageUrl: "http://example.com/dogfood.jpg")

let transactionItems = [firstItem, secondItem]

/*
  Construct a BVTransaction 
  OrderId, orderTotal, and orderItems are required
  You may include any other key value params you'd like
  BVTransaction also has convenience setters for commonly used params
*/

let transaction = BVTransaction(orderId:"order id", 
                          orderTotal: 33.11, 
                          orderItems: transactionItems, 
                          andOtherParams: ["state":"TX","email":"some.one@domain.com"])

transaction.shipping = 4.99
transaction.tax = 2.14

/*
  Use the BVPixel to track the Conversion Transaction Event
*/

BVPixel.trackConversionTransaction(transaction)

```

### Using BV Pixel to track generic non-commerce conversions: 

**Objective-C**

```objective-c
/*
  Construct a BVConversion 
  Type and value are required. Label is recommended 
  You may include any other key value params you'd like
*/

  BVConversion *conversion = [[BVConversion alloc]init:@"BroucherDownload"
                                                 value:@"YourDefinedValue"
                                                 label:@"Model xyz brochure"
                                           otherParams:@{@"state":@"TX", @"email":@"some.one@domain.com"}];

/*
  Use the BVPixel to track the Non-commerce Conversion Event
*/

  [BVPixel trackNonCommerceConversion:conversion];

```

**Swift**

```swift

/*
  Construct a BVConversion 
  Type and value are required. Label is recommended 
  You may include any other key value params you'd like
*/

  let conversion = BVConversion("BrochureDownload", 
                         value: "YourDefinedValue", 
                         label: "Model xyz brochure", 
                         otherParams: ["state":"TX","email":"some.one@domain.com"])

/*
  Use the BVPixel to track the Non-commerce Conversion Event
*/

  BVPixel.trackNonCommerceConversion(conversion)

```