In addition to the wiki documentation you are now reading, the BVSDK also offers API documention via XCode's Documentation and Reference as well as stand-alone HTML documentation.

## Using Header Doc

There are a few ways you can view the BVSDK documetation within XCode.

1. Documentation & Reference search

	* From the XCode menu bar select **Window > Documentation and API Reference**

	* Show the navigator in the Documentation window: 
	[[/img/xcode_doc_navigator_button.png]]

	* In the Documentation Navigator, select **Bazaarvoice iOS SDK Documentation**: 
	[[/img/xcode_bvsdk_documentation.png]]


1. Code completion
	
	All publicly exposed types (classes, enumerations) in the BVSDK begin with the prefix `BV*`. In order to find the classes available in the BV modules you have imported, simply type `BV` in the editor:

	[[/img/xcode_code_completion.png]]

1. Reference links

	XCode also supports reference links in quick tip helps when clicking `option + <type>` in the editor. Clicking any of the Reference links in the quick reference views will bring you to the associated documentation in XCode's Documentation and API reference.

	[[/img/xcode_reference_links.png]]

1. Local HTML documentation

	The BVSDK API documentation is also exported as local HTML. You can view the documentation in your favorite web browser by opening `index.html` in the `docs` folder at the root of the `bv-ios-sdk` repository.

## Coding conventions

### Classes and enumerations

All visible classes and enumerations within the BVSDK start with the prefix `BV`.

### Private / Internal Headers

Anything that is not documented, labeled internal, or in Private folders should not be considered public API and may change in any release.

### Deprecated headers

Take note for any warnings in your code for deprecations. Any API marked for deprecation may be removed in a future point release.

### Asserts

We have taken care to place asserts to halt your application where the SDK is misconfigured. If you assert in the application, review the misconfiguration and update your code.
