# hardware/interfaces for the POCO F3

The interfaces between Android and the phone's drivers, from Evolution X, with one change on top. It protects the sound service on phones with an older audio driver, like the POCO F3, Redmi K40 and Mi 11X (alioth, Snapdragon 870).

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

## What is different here

- **The sound service cannot crash on missing driver functions.** Android can ask an audio driver about dual mono, the audio description volume and the playback speed. Drivers older than audio device API 3.2 may not have these functions. Android now answers "not supported" for them.

What went wrong before: Android looked for each function at a fixed place in the driver's memory. In an older driver that place can hold private data, which Android could then run as if it were code. That crashes the audio service, and the sound stops with it.

The change covers six calls in `audio/core/all-versions/default/StreamOut.cpp`:

| Feature | Calls |
| --- | --- |
| Dual mono | `getDualMonoMode`, `setDualMonoMode` |
| Audio description volume | `getAudioDescriptionMixLevel`, `setAudioDescriptionMixLevel` |
| Playback speed | `getPlaybackRateParameters`, `setPlaybackRateParameters` |

Drivers with API 3.2 or newer work as before. This does not add the features to older drivers.

## Use it

Checkout path `hardware/interfaces`, branch `aosp-17`. In a synced Evolution X tree:

```sh
cd hardware/interfaces
git fetch https://github.com/PocoF3Releases/android_hardware_interfaces aosp-17
git checkout FETCH_HEAD
```

The [organization page](https://github.com/PocoF3Releases) has the full steps.

## Take the fix for another device

Run the `git fetch` above, then pick the commit instead of the checkout:

```sh
git cherry-pick b6e4906e252a20b16816e2e665b0091ff292e8da
```

There is no config to set. The driver's own version number decides. It matters if your device uses the HIDL audio HAL, version 6 or newer, with an audio driver older than API 3.2. Devices with an AIDL audio HAL do not use this code.

It was checked on the POCO F3 only, not with other audio drivers.

## Credits

Based on [Evolution X hardware_interfaces](https://github.com/Evolution-X/hardware_interfaces), branch `cnb-q2`. License: Apache 2.0, see [NOTICE](../NOTICE).
