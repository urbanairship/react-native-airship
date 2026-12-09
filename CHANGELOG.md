# React Native Module 27.0.0 Changelog

## Version 27.1.0 - December 9, 2026

Minor release that updates the Android and iOS SDKs to 21.3.0, fixes `Airship.getLaunchDeepLink()` on iOS cold starts from a notification tap, and adds content sizing to `AirshipEmbeddedView`.

### Changes
- Updated Android SDK to [21.3.0](https://github.com/urbanairship/android-library/releases/tag/21.3.0)
- Updated iOS SDK to [21.3.0](https://github.com/urbanairship/ios-library/releases/tag/21.3.0)
- Fixed `Airship.getLaunchDeepLink()` returning `null` on iOS when the app is cold-started by tapping a notification
- Added a `sizeToContent` prop to `AirshipEmbeddedView`, and support for an ordered list of instance IDs in its `selection`
- Fixed `AirshipEmbeddedView` drawing outside its box when it has no height
- Fixed the iOS-only push authorization methods never resolving on Android
- Reduced repeated work on Android before Airship takes off, which could contribute to ANRs


## Version 27.0.0 - September 21, 2026

Major release that adds experimental Swift Package Manager support on iOS, updates the native Airship SDKs to 21.x, and raises platform requirements. See the [Migration Guide](https://github.com/urbanairship/react-native-airship/blob/27.0.0/MIGRATION.md) for upgrade details.

### Changes
- Added experimental Swift Package Manager support for React Native 0.87+'s SwiftPM integration (`npx react-native spm`); CocoaPods remains the default integration
- Updated Android SDK to [21.0.2](https://github.com/urbanairship/android-library/releases/tag/21.0.2)
- Updated iOS SDK to [21.0.2](https://github.com/urbanairship/ios-library/releases/tag/21.0.2)
- Raised the minimum supported React Native version to 0.85.0
- Raised the minimum supported Android SDK to 26
- iOS: CocoaPods integration now requires `use_frameworks! :linkage => :dynamic` in your Podfile, since the Airship SDK dependency is pulled in through React Native's CocoaPods+SPM bridge rather than a published pod
- iOS: Xcode 27+ is now required to build the SDK
