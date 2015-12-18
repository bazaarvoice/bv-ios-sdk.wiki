This guide provides info on updating from previous versions of the BVSDK and BVAdvertising.

## Updating from BVSDK V2

If you were previously using version 2 of this SDK, it only supported the Conversations API. If you only want to continue to use the Converstaions API there should be no migration needed except up the sources and/or your Podfile.

## Updating from BVSDK V1

The SDK was updated to version 2 on **January, 2013**. If updating from version 1, see the included V2UpdateGuide for information on how to update a project using the old BV iOS SDK to version 2.

## Upgrading from previous versions of the BVSDK using the `BVSDK.framework`

If you have a previous version of the BVSDK in your project, chances are you have `BVSDK.framework` in your project. Updating should be smooth and quick - simply delete BVSDK.framework and follow installation instructions below. All existing functionality should remain unchanged - so just follow the installation instructions below to get the updated SDK with proper 64-bit support and various bug fixes and improvements.