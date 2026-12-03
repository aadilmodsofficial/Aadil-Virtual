<div align="center">

<img src="assets/icon.png" width="120" alt="Aadil Virtual logo">

# Aadil Virtual

**Run your Android apps and games in a separate virtual space. Play modded games, test your own mods. No root needed.**

[![Release](https://img.shields.io/github/v/release/aadilmodsofficial/Aadil-Virtual?label=latest&color=blue)](https://github.com/aadilmodsofficial/Aadil-Virtual/releases/latest)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](#requirements)
[![Arch](https://img.shields.io/badge/arch-arm64--v8a-orange)](#requirements)
[![Downloads](https://img.shields.io/github/downloads/aadilmodsofficial/Aadil-Virtual/total)](https://github.com/aadilmodsofficial/Aadil-Virtual/releases)

[**⬇ Download the latest APK**](https://github.com/aadilmodsofficial/Aadil-Virtual/releases/latest) · [Website](https://app.aadilmods.com/virtual) · [Telegram](https://t.me/aadilmodsofficial) · [Discord](https://discord.gg/4X8Hhgwc5A)

</div>

---

## Features

- **No root.** Works on a normal phone without changing your system.
- **Isolated virtual space.** Apps inside keep their own data and storage, apart from your main apps.
- **Account slots.** Make several spaces, each with its own games, data and Google account.
- **Google services built in.** Sign in with Google in games that need it.
- **Game library.** Browse, install and launch games from inside the app. Mods update automatically on each launch.
- **Developer mode.** Install any app from your phone into the virtual space and launch it with Offset Tester or your own library.
- **Light and dark themes.**

## Mods

### Play modded games
- Open the **Games** tab, pick a game and tap install. The mod is set up for you.
- **Mods update automatically** every time you launch the game, so you always have the latest version.
- **Premium mods** are available with [VIP](https://app.aadilmods.com/virtual/plans).
- Each account slot keeps its own game data and Google account, so you can play on several accounts.
- v1.9 adds support for **PairIP-protected games** and improved anti-detection.

### Make and test your own mods (Developer mode)
Sign in, then turn on **Developer mode** in the More tab. Install any app or game from your phone into the virtual space and launch it in one of three ways:

| Launch mode | What it does |
|---|---|
| **As it is** | Nothing is added. Check that an app runs, or keep a separate copy of it. |
| **Offset Tester** | Loads [Offset Tester](https://app.aadilmods.com/offsettester/) into the game so you can test offsets while it runs. |
| **My own library (.so)** | Loads your own arm64 library into the game. Aadil Virtual calls its `nativeInit` when the game opens. |

Use **Load in activity** to load your library on a specific screen (for example after the login screen).

```cpp
#include <jni.h>

extern "C"
JNIEXPORT void JNICALL
Java_com_aadil_virtual_helper_AadilGuest_nativeInit(JNIEnv *env, jclass clazz,
        jobject context, jobject activity, jstring activityName) {
    // Runs once per launch, on the main thread, when the target activity opens.
}
```

- Build for **arm64-v8a**, and keep `nativeInit` short (start your own thread for heavy work).
- A library without `nativeInit` still loads, so static constructors run.
- Developer mode has its own Google services slot for testing sign-in.

**Don't want to start from zero?** [Aadil Native Menu](https://github.com/aadilmodsofficial/Aadil-Native-Menu) is our open-source mod menu template (floating menu, KittyMemory patching, hooks, string obfuscation). Set `LOAD_FROM_APK = false` in `Main.cpp`, build it and load it with **My own library (.so)**.

Full guide: [app.aadilmods.com/virtual/developer](https://app.aadilmods.com/virtual/developer)

### Publish your mod in the app
Made a working mod? You can have it published in Aadil Virtual. It can't be for a game that is already in the app or that Aadil plans to work on. See the rules on the [Developer mode page](https://app.aadilmods.com/virtual/developer) and contact Aadil on [Telegram](https://t.me/aadilmodsofficial) or [Discord](https://discord.gg/4X8Hhgwc5A).

## Screenshots

<p align="center">
  <img src="assets/screenshot-1.jpg" width="19%" alt="Games">
  <img src="assets/screenshot-2.jpg" width="19%" alt="Game details">
  <img src="assets/screenshot-3.jpg" width="19%" alt="Developer mode">
  <img src="assets/screenshot-4.jpg" width="19%" alt="Account and settings">
  <img src="assets/screenshot-5.jpg" width="19%" alt="Google services slots">
</p>

## Requirements

| | |
|---|---|
| Android | 7.0 or newer |
| CPU | arm64-v8a (64-bit ARM) only |
| Root | Not required |

Tested on Android 11, 15, 16 and 17, and on LDPlayer (Android 9).

## Install

1. Download `Aadil_Virtual_vX.Y_Official.apk` from the [latest release](https://github.com/aadilmodsofficial/Aadil-Virtual/releases/latest).
2. Open the file and allow **Install unknown apps** for your browser or file manager if Android asks.
3. Open Aadil Virtual, add an app or game to a slot, and launch it.

Setup guide: [app.aadilmods.com/virtual/setup](https://app.aadilmods.com/virtual/setup)

## Free and VIP

| | Free | VIP |
|---|---|---|
| Launching games | Quick activation, resets daily | Always on, no activation |
| Modded games & automatic mod updates | Yes | Yes |
| Developer mode | Yes | Yes |
| Premium mods | No | Yes |
| Support | Standard | Priority |
| Devices | Activated per device | One device at a time (move it with a reset request) |

VIP plans: [app.aadilmods.com/virtual/plans](https://app.aadilmods.com/virtual/plans)

## FAQ

**Do I need root?**
No.

**Why does the app list so many permissions?**
Games running inside the virtual space may need them, so the app has to declare them. Aadil Virtual itself only asks for notifications (Android 13+). Other permissions are asked for only when a game inside needs them.

**Can I use VIP on two phones?**
No. VIP works on one device at a time. Send a reset request to move it to a new phone.

**Do mods update by themselves?**
Yes. Every time you launch a game, Aadil Virtual checks for a newer mod and updates it.

**Can I load my own mod menu?**
Yes. Turn on Developer mode and launch the game with **My own library (.so)**. See [Developer mode](https://app.aadilmods.com/virtual/developer).

**My phone is 32-bit. Will it work?**
No. Only arm64 devices are supported.

## Support

- Help: [app.aadilmods.com/virtual/help](https://app.aadilmods.com/virtual/help)
- Telegram: [t.me/aadilmodsofficial](https://t.me/aadilmodsofficial)
- Discord: [discord.gg/4X8Hhgwc5A](https://discord.gg/4X8Hhgwc5A)
- Instagram: [@aadilmods](https://instagram.com/aadilmods)

Please report bugs in [Issues](https://github.com/aadilmodsofficial/Aadil-Virtual/issues). Include your phone model, Android version and the app or game you were running.

## Legal

This repository hosts release builds only. Source code is not published.
[Privacy policy](https://app.aadilmods.com/virtual/privacy) · [Terms](https://app.aadilmods.com/virtual/terms)

© 2026 Aadil Mods. All rights reserved.
