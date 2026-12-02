# Rediads Mediation Adapter (Unity)

The Rediads custom event for AdMob mediation and Google Ad Manager, **with no game code**. The package
adds only the native Rediads SDKs; you set Rediads up as custom events in your mediation groups (AdMob)
or yield groups (Ad Manager), and Google's Mobile Ads plugin does the rest. Version 0.1.0, with
the iOS SDK 0.1.6 and the Android SDK 0.1.4.

Needs Google's Mobile Ads Unity plugin, added your usual way, with Google's native SDK 23.0.0 or later
on Android and 12 or 13 on iOS. It doesn't need the other Rediads packages.

Class name (the same for every format):

| Platform | Class name |
|---|---|
| Android | `com.rediads.admob.RediadsMediationAdapter` |
| iOS | `RediadsMediationAdapter` |

Parameter, for example:

```json
{"account":"YOUR_ACCOUNT_ID","placement":"level_end","floor":"5.00"}
```

Installation and the full guide: https://github.com/rediads-hq/rediads-unity
