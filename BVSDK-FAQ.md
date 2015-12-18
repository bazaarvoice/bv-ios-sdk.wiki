## Does the BVSDK Use IDFA?

Yes, the IDFA is used for both the BVAdvertising and BVRecommendations modules. The BVSDK will check if the user has "Limit Ad Tracking" enabled, and respects it if enabled.

Any applications using the BVAdvertising or BVRecommendations modules will need to submit their applications via iTunes Connect letting Apple know that IDFA is using for targeted advertising.

## How do I check out older versions of the SDK?

Older versions of the SDK are tagged according to version number. You can list available versions with `git tag`

Run `git checkout [tag]` to switch to a previous release.