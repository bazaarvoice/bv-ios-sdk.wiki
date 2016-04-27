This page desribes how to use the Curations Custom Post API in order to send comments and photos to any of your custom groups.

## Pre-requisites

 * You should have a project with the BVCurations module installed as described in [BVCurations](./BVCurations). 

## Creating a Custom Post Request

There are only 2 classes you need to be familiar with to create a Custom Post:

   * **BVCurationsAddPostRequest** - This class provides default initalizers with the required parameters used to make the request. You can set any of the other properties defined in `BVCurationsAddPostRequest.h` when posting custom content.
   * **BVCurationsPhotoUploader** - This class provides a `NSURLSessionUploadTask` wrapper that performs an asynchronous HTTP request with the properties set in the `BVCurationsAddPostRequest` object.

## Example Custom Post

In the examples below, we upload an image from a URL. You can also upload an image from a `UIImage` from the photo gallery or camera.

### Swift

``` Swift
	import BVSDK
...

        // Required parameters
        let aliasInput = "username"
        let tokenInput = "user_token"
        let textInput = "This is the user comment."
        let groupsInput = ["YOUR-GROUP"]
        let image = UIImage(named: "YOUR_IMAGE_NAME_GOES_HERE")
        
        let params = BVCurationsAddPostRequest(groups: groupsInput,
            withAuthorAlias: aliasInput,
            withToken: tokenInput,
            withText: textInput,
            withImage: image!)
        
        // Some optional parameters
        params.tags = ["tag1", "some-other-tag"]
        // alternatively, you can upload a photo(s) via HTTPS instead of a UIImage
        //params.photos = ["https://upload.wikimedia.org/wikipedia/commons/6/6f/Einstein-formal_portrait-35.jpg"]
        
        let uploadAPI = BVCurationsPhotoUploader()
        
        uploadAPI .submitCurationsContentWithParams(params,
            completionHandler: { () -> Void in
                print("Upload success!")
            }) { (error) -> Void in
                print(error.localizedDescription)
        }
        

```

### Objective-C

``` objective-c
	#include <BVSDK/BVCurations.h>

...
	
    // Required params
    NSString *aliasInput = @"username";
    NSString *tokenInput = @"user_token";
    NSString *textInput = @"This is the user comment";
    NSArray *groupsInput = @[@"YOUR-GROUP"];
    UIImage *image = [UIImage imageNamed:@"YOUR_IMAGE_NAME_GOES_HERE"];
    
    BVCurationsAddPostRequest *params = [[BVCurationsAddPostRequest alloc]
                                         initWithGroups:groupsInput
                                         withAuthorAlias:aliasInput
                                         withToken:tokenInput
                                         withText:textInput
                                         withImage:image];
    
    // Some optional params
    params.tags = @[@"tag1", @"some-other-tag"];
    // alternatively, you can upload a photo(s) via HTTPS instead of a UIImage
    //params.photos = @[@"https://upload.wikimedia.org/wikipedia/commons/6/6f/Einstein-formal_portrait-35.jpg"];
    
    BVCurationsPhotoUploader *uploadAPI = [[BVCurationsPhotoUploader alloc] init];
    
    [uploadAPI submitCurationsContentWithParams:params completionHandler:^(void) {
        // completion
        NSLog(@"Successful Post!");
    } withFailure:^(NSError *error) {
        // error
        NSLog(@"ERROR: %@", error.localizedDescription);
    }];

```

### Verifiying Uplaod

Once you have a successful Custom Post created, you can check the management console to verify the content has been uploaded and is ready for moderation:

[[/img/curations/curations_successful_custom_post.png]]