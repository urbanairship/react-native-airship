# React Native Module 26.0.0 Changelog

## Version 26.13.0 - December 9, 2026

Minor release that updates the iOS SDK to 20.12.2 and the Android SDK to 20.12.3, fixes `Airship.getLaunchDeepLink()` on iOS cold starts from a notification tap, and moves the iOS dependencies to Swift Package Manager, since CocoaPods trunk is now read-only and the Airship pods can no longer be published.

### **Required iOS change: use dynamic frameworks**
**Add `use_frameworks! :linkage => :dynamic` to your `ios/Podfile` (after `prepare_react_native_project!`), then run `pod install`.** The Airship SDK and `AirshipFrameworkProxy` are now pulled in through React Native's CocoaPods+SPM bridge (`spm_dependency`) instead of published pods. Without dynamic linkage, `pod install` or the build will fail, and static linking can produce duplicate-symbol errors at link time. This also requires React Native 0.75 or newer.

**Native iOS extension code:** the `AirshipKit` umbrella module is no longer available. If your app imports `AirshipKit` (for example in an `AirshipPluginExtender`), import the specific modules you use instead, such as `AirshipCore`, `AirshipAutomation`, `AirshipMessageCenter`, `AirshipPreferenceCenter` or `AirshipFeatureFlags`.

### Changes
- Updated iOS SDK to [20.12.2](https://github.com/urbanairship/ios-library/releases/tag/20.12.2), fixing app restore detection so a device restored from a backup no longer keeps the previous device's channel, which could leave pushes going to the old device
- Updated `AirshipFrameworkProxy` to 15.16.4, fixing `Airship.getLaunchDeepLink()` returning `null` when the app is cold-started by tapping a notification
- iOS dependencies are now resolved with Swift Package Manager through `spm_dependency` instead of CocoaPods
- Updated Android SDK to [20.12.3](https://github.com/urbanairship/android-library/releases/tag/20.12.3), which includes:
  - Fixed `getSubscriptionLists()` returning a stale, previously-cached result for contact and channel subscription lists when read shortly after a prior screen/subscriber had stopped observing
  - Fixed a device staying on an anonymous contact after its contact was deleted, instead of identifying again with its named user
  - Fixed Scene pager and legacy banner animation issues
  - Fixed crashes when opening a Message Center message on devices where WebView throws while starting Safe Browsing, and when Firebase Performance Monitoring throws while Airship closes a network connection


## Version 26.12.0 - September 1, 2026

Minor release that adds `Airship.getLaunchDeepLink` for retrieving the deep link that launched the app from a cold start.

### Changes
- Added `Airship.getLaunchDeepLink()` to retrieve the deep link that triggered a cold or background launch


## Version 26.11.1 - September 25, 2026

Patch release that updates the Android SDK to 20.12.1.

### Changes
- Updated Android SDK to [20.12.1](https://github.com/urbanairship/android-library/releases/tag/20.12.1), fixing `getSubscriptionLists()` returning a stale, previously-cached result for contact and channel subscription lists when read shortly after a prior screen/subscriber had stopped observing

## Version 26.11.0 - August 27, 2026

Minor release that updates the Android SDK to 20.12.0 and the iOS SDK to 20.12.0.

### Changes
- Updated Android SDK to [20.12.0](https://github.com/urbanairship/android-library/releases/tag/20.12.0)
- Updated iOS SDK to [20.12.0](https://github.com/urbanairship/ios-library/releases/tag/20.12.0)


## Version 26.10.1 - August 19, 2026

Patch release that updates the Android SDK to 20.11.1.

### Changes
- Updated Android SDK to [20.11.1](https://github.com/urbanairship/android-library/releases/tag/20.11.1)


## Version 26.10.0 - August 12, 2026

Minor release that updates the Android SDK to 20.11.0.

### Changes
- Updated Android SDK to [20.11.0](https://github.com/urbanairship/android-library/releases/tag/20.11.0)
- Fixed an Android build failure in the embedded view manager on newer Kotlin versions ([#753](https://github.com/urbanairship/react-native-airship/issues/753))


## Version 26.9.0 - July 23, 2026

Minor release that updates the Android SDK to 20.10.0 and the iOS SDK to 20.11.0, adds a pending embedded listener, and fixes a message center mark-as-read regression on iOS.

### Changes
- Updated Android SDK to [20.10.0](https://github.com/urbanairship/android-library/releases/tag/20.10.0)
- Updated iOS SDK to [20.11.0](https://github.com/urbanairship/ios-library/releases/tag/20.11.0)
- Added `addPendingEmbeddedListener` to `AirshipInApp`
- Fixed message center mark-as-read regression on iOS


## Version 26.8.0 - July 13, 2026

Minor release that updates the Android SDK to 20.9.0 and the iOS SDK to 20.10.0; adds improved prioritization control for embedded displays, and fixes a bug causing messages to fail to render in the embedded message view.

### Changes
- Updated iOS SDK to [20.10.0](https://github.com/urbanairship/ios-library/releases/tag/20.10.0)
- Updated Android SDK to [20.9.0](https://github.com/urbanairship/android-library/releases/tag/20.9.0)
- Fixed native (Scenes) messages failing to render in the embedded message view
- Added a `selection` parameter to `AirshipEmbeddedView` to pick which pending instance displays, by priority or a specific instance ID

## Version 26.7.0 - June 25, 2026

Minor release that updates the iOS SDK to 20.8.1 and the Android SDK to 20.8.1.

### Changes
- Updated iOS SDK to [20.8.1](https://github.com/urbanairship/ios-library/releases/tag/20.8.1)
- Updated Android SDK to [20.8.1](https://github.com/urbanairship/android-library/releases/tag/20.8.1)
- Fixed iOS Message Center inbox failing to load after upgrading across SDK versions that changed the Core Data model

## Version 26.6.0 - June 12, 2026

Minor release that updates the Android SDK to 20.7.4 and the iOS SDK to 20.7.2.

### Changes
- Updated Android SDK to [20.7.4](https://github.com/urbanairship/android-library/releases/tag/20.7.4)
- Updated iOS SDK to [20.7.2](https://github.com/urbanairship/ios-library/releases/tag/20.7.2)


## Version 26.5.0 - May 1, 2026

Minor release that updates the Android SDK to 20.7.0 and the iOS SDK to 20.7.0.

### Changes
- Updated Android SDK to [20.7.0](https://github.com/urbanairship/android-library/releases/tag/20.7.0)
- Updated iOS SDK to [20.7.0](https://github.com/urbanairship/ios-library/releases/tag/20.7.0)

## Version 26.4.1 - April 10, 2026

Patch release that fixes a `UIViewControllerHierarchyInconsistency` crash in the Airship embedded view wrapper on iOS when an embedded view is pushed and popped on a navigation stack.

### Changes
- Fixed iOS embedded view wrapper to properly remove its hosted `UIHostingController` as a child view controller when its window is detached, avoiding a `UIViewControllerHierarchyInconsistency` crash on re-attachment.

## Version 26.4.0 - April 1, 2026

Minor release that updates the Android SDK to 20.6.1 and the iOS SDK to 20.6.0.

### Changes
- Updated Android SDK to [20.6.1](https://github.com/urbanairship/android-library/releases/tag/20.6.1)
- Updated iOS SDK to [20.6.0](https://github.com/urbanairship/ios-library/releases/tag/20.6.0)

## Version 26.3.0 - March 17, 2026

Minor release that updates the Android SDK to 20.5.0 and the iOS SDK to 20.5.0.

### Changes
- Updated Android SDK to [20.5.0](https://github.com/urbanairship/android-library/releases/tag/20.5.0)
- Updated iOS SDK to [20.5.0](https://github.com/urbanairship/ios-library/releases/tag/20.5.0)


## Version 26.2.0 - February 2, 2026

Minor release that updates the native SDKs, improves logging, and resolves UI event name conflicts.

### Changes
- Updated Android SDK to [20.2.0](https://github.com/urbanairship/android-library/releases/tag/20.2.0)
- Updated iOS SDK to [20.3.0](https://github.com/urbanairship/ios-library/releases/tag/20.3.0)
- Pinned Swift version to 6.0 for the Airship React Native module
- Resolved MessageView UI event name conflicts
- Improved logging

## Version 26.1.0 - January 20, 2026

Minor release that includes accessibility improvements for Message Center and fixes a potential crash on Android.

### Changes
- Updated Android SDK to [20.1.1](https://github.com/urbanairship/android-library/releases/tag/20.1.1)
- Updated iOS SDK to [20.1.1](https://github.com/urbanairship/ios-library/releases/tag/20.1.1)
- Fixed a potential crash in Android Scenes with specific image and display settings.
- Improved VoiceOver focus handling for Message Center on iOS.
- Fixed an issue where the Message Center title was not being marked as a heading on Android.


[Migration Guide](https://github.com/urbanairship/react-native-airship/blob/main/MIGRATION.md)

## Version 26.0.0 - December 8, 2025

This major release updates the native Airship SDKs to 20.0 and adds support for React Native 0.82+. It includes breaking changes—primarily affecting build configurations and native customizations—as well as an updated support policy. For detailed upgrade instructions, please consult the [Migration Guide](https://github.com/urbanairship/react-native-airship/blob/main/MIGRATION.md).

### Changes
- Updated Android SDK to [20.0.4](https://github.com/urbanairship/android-library/releases/tag/20.0.4)
- Updated iOS SDK to [20.0.2](https://github.com/urbanairship/ios-library/releases/tag/20.0.2)
- Added support for React Native 0.82+
- Updated minimum iOS deployment target to 16.0
- Xcode 26+ is now required
- Removed deprecated `AirshipExtender` on Android
- Removed deprecated forward listener/delegate interfaces
- Removed support for React Native old architecture
- Removed pre-generated code from the package
