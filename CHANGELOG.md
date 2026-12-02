# Changelog

## 0.1.0

The first release without "beta".

- Native SDKs: Android 0.1.4 (was 0.1.0-beta1) and iOS 0.1.6 (was 0.1.3) in all packages. They bring the
  fixes since the beta: banner refresh and `stopRefresh()`, the cold-connection budget, telemetry, no device
  IDs for child-directed apps, the crash-review fixes, Google's SDK no longer bundled on Android (the game's
  Google Mobile Ads plugin decides its version), and on Android ads switch off below Android 10.
- `com.rediads.ads.mediation` (new): the Rediads custom event for AdMob and Google Ad Manager mediation
  with no game code. It adds only the native SDKs.
- Android: a null placement, reward type or account ID no longer crashes the game; it is treated as
  empty. Errors the native SDK throws in the bridges reach C# as failed loads or Failed events instead.
- Android 9 and older: the Rediads SDK stays off there (Android SDK after 0.1.0-beta1, error code
  `UNSUPPORTED_OS`). New `RediadsAds.IsSupportedDevice` is false on those devices; `Start` and every load
  fail with "Android 10 or newer is needed …", and `RediadsAdMob` gets "No Rediads bid: Android 10 or
  newer is needed …". Android 10 and newer, and iOS, are unchanged.
- iOS: the native bool return of `IsReady` and the bool arguments are marshalled as 1-byte C `bool`.

## 0.1.0-beta1

First public beta.

- `com.rediads.ads`: Rediads banners, interstitials and rewarded ads (iOS SDK 0.1.3, Android SDK
  0.1.0-beta1).
- `com.rediads.ads.admob`: Rediads bids in AdMob mediation.
- `com.rediads.ads.gam`: Rediads in Google Ad Manager, bidding-only and SDK-rendered.
- Install from the Package Manager (Git URL) or as .unitypackage files.
