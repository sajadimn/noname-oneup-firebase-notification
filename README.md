Firebase Notification Unity Package
===

## Description
Firebase Cloud Messaging (push notifications) for Android and iOS. It does not need Firebase Analytics: it starts Firebase itself.

- `FirebaseNotification.Instance.Init()`: call it once at boot. It is safe to call twice and does nothing harmful when Firebase or its config file is missing (it logs a warning). In the Editor it does not start Firebase, because Firebase Messaging only runs on devices.
- `RequestPermission(granted => …)`: asks for notification permission (iOS, Android 13+). Your project decides when.
- `SetDefaultChannelName(name)`: names the default channel, for example in the player's language. Call it any time; it applies at once after `Init`.
- `Subscribe(topic)` / `Unsubscribe(topic)`: kept until Firebase is ready.
- `Token`, `TokenReceived`, `MessageReceived` (`FirebaseNotificationMessage`: from, messageId, title, body, opened, data), `IsReady`, `IsInitStarted`.
- Android: the package never edits a manifest in your project. It writes its own `Assets/Plugins/Android/FirebaseNotification.androidlib` from the config (default icon, color, channel), and at the end of each Android build it makes `com.google.firebase.MessagingUnityPlayerActivity` the launcher in Unity's generated Gradle copy, so any manifest you swap in before a build works with no Firebase lines in it. Intent-filters on your launcher (for example a payment return scheme) stay on it. A manifest that already declares `MessagingUnityPlayerActivity` is left as it is. Firebase's Messaging library declares `MessageForwardingService`.
- Channel: with a channel id and name in the config, `Init` creates that channel on Android 8+ (default importance). Firebase only uses a channel that exists; without it messages go to Android's "Miscellaneous" channel.

## Dependencies
- [noname-oneup-singleton](https://github.com/sajadimn/noname-oneup-singleton). Add it to `Packages/manifest.json` before this package.
- Firebase App and Messaging. The package installs them from Google's registry into `LocalPackages` (with the External Dependency Manager) unless Firebase is already in `Assets/Firebase`. `OneUp/FirebaseNotification/Update SDKs` updates them. Use the same Firebase version as any other Firebase package in the project.
- Your Firebase config files (`google-services.json`, `GoogleService-Info.plist`) stay in your project.

## How to use
1. Add this package. It creates `Assets/Settings/FirebaseNotification/Resources/FirebaseNotificationConfig.asset` and the SDK versions config.
2. In the config, set the default icon (a drawable name), color, channel id and name, topics and whether to ask for permission at `Init`.
3. Call `FirebaseNotification.Instance.Init();` at boot.

## Unity versions
Works on Unity 2021.3 and newer, including Unity 6.7. It installs Firebase 13.17.1 by default (Firebase 14 needs Swift Packages for iOS builds). Google's External Dependency Manager is deprecated: add [noname-oneup-dependency-manager](https://github.com/sajadimn/noname-oneup-dependency-manager) to use Unity's External Dependency Manager instead (Unity 2022.3 and newer).

## Changelog
- 1.1.2: web builds log one warning and start nothing; `RequestPermission` answers `false`.
- 1.1.1: default Firebase 13.17.1.
