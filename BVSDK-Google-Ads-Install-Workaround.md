When attempting to install the **BVAdvertising** module with a Swift project, you may encounter an error when running `pod install`:

```
[!] The 'Pods-PROJECTNAME' target has transitive dependencies that include static binaries:
(/Users/USER_NAME/Example/PROJECTNAME/Pods/Google-Mobile-Ads-SDK/GoogleMobileAdsSdkiOS-7.6.0/GoogleMobileAds.framework)
```

This error occurs when you have enabled dynamic frameworks in your Podfile with `use_frameworks!`. If you encounter this error you will either need to:

1. Install the SDK manually
   *OR*
1. Install the SDK via Pod file without using `use_frameworks!` and use the Objective-C bridging header.

This issue is being [tracked with Google here](https://github.com/googleads/googleads-mobile-ios-examples/issues/12).