# Nearly

**Private, offline file sharing between Android phones.**

Nearly sends photos, videos and files directly from one Android phone to another. It needs no internet
connection, no account and no cloud. It works on phones of any brand, including phones without Google Play
services (Xiaomi/HyperOS, OPPO/ColorOS, vivo/OriginOS, Huawei, Honor and others).

![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/version-0.1.0-2563EB)
![License](https://img.shields.io/badge/license-Apache%202.0-blue)

> Nearly is an independent project. It is not made by, affiliated with or endorsed by Google, Samsung or Apple.

## Features

- **Finds nearby phones** over Bluetooth, your Wi-Fi network or Wi-Fi Direct.
- **Works without a shared Wi-Fi network**: phones that only see each other over Bluetooth set up a direct Wi-Fi link automatically.
- **Easy pairing** with a 6-digit code or a QR code; trusted devices are remembered.
- **Encrypted transfers** (mutually authenticated TLS), and every file is checked with SHA-256 after it arrives.
- **Nothing is saved until you tap Accept.** You always see who is sending and which files first.
- Received files go to `Download/Nearly`. File names are cleaned and free space is checked before anything is written.
- **Send to an iPhone, iPad or computer** through a private local web page that opens in any browser (nothing to install on the other device).
- Profile name, photo and avatar colour; custom app logo; light and dark theme.
- Transfer history, connection help and a compatibility report for your phone.

## Privacy

- Files go directly between the devices. They are never uploaded anywhere.
- No analytics on your files or their contents. No ads. No account.
- Incoming transfers are never accepted automatically from unknown phones.

## Requirements

- Android 8.0 (API 26) or newer, with Bluetooth on.
- For sending without a shared network: Wi-Fi switched on on both phones (they don't need to join a network),
  Android 10 or newer on the sending phone, and Location on for receivers running Android 12 or older.

## Install

1. Download [`Nearly-0.1.0-sideload.apk`](Nearly-0.1.0-sideload.apk) from this repository.
2. Open it on your phone and allow installing from this source when asked.
3. Open Nearly, set your name, and allow *Nearby devices* / *Bluetooth* when asked.

**To share:** tap **Send**, pick files, and choose the other phone. On the other phone, open **Receive**
(or keep Nearly open if you're already paired), check the sender and files, and tap **Accept**.

## Experimental: share with phones that don't have Nearly

Nearly can also exchange files with nearby Android phones that do **not** have Nearly installed, using their
built-in sharing. This option is **off by default**.

<details>
<summary>How to turn it on and use it</summary>

**Turn it on**
1. Open Nearly and go to **Settings**.
2. Scroll to **Experimental, unofficial**.
3. Turn on **Compatible with nearby Android phones (unofficial)**.
4. Read the note that appears and tap **Turn on**.

**Use it**
- Both phones must be on the same Wi-Fi network.
- On the other phone, set its built-in sharing visibility to *Everyone*.
- Send and receive in Nearly as usual. You still see the sender, the file list and a 4-digit code, and nothing is saved until you tap Accept.

**Please note**
- This option is only in the sideload APK, not in the Google Play version.
- It is unofficial and experimental. It is based on independent, publicly documented research of how those phones
  communicate, not on any official API, so it may fail on some phones or stop working after a system update.
- Files still go directly over your Wi-Fi network, never through the internet.
- Turn it off at any time with the same switch. The main Nearly-to-Nearly sharing does not depend on it.

</details>

## Status

Version 0.1.0. Tested on Android emulators. Testing on many real phone brands is still in progress,
especially Wi-Fi Direct between different brands.

## Credits

The unofficial option uses or credits:
- Protocol definitions from google/nearby and google/ukey2, Copyright Google LLC (Apache License 2.0).
- Protocol notes from NearDrop by Grishka (The Unlicense, public domain).
- The 4-digit code algorithm described in Chromium's Nearby Share code, Copyright The Chromium Authors (BSD 3-Clause License).
- Ideas from rquickshare by Martichou (GPL-3.0; credited only, no code used).

Full notices are in the app under **Settings → About**.

## License

[Apache License 2.0](LICENSE)

## Trademarks

Android is a trademark of Google LLC. Quick Share is a trademark of its respective owners. AirDrop, iPhone and
iPad are trademarks of Apple Inc. Nearly does not use AirDrop and is not affiliated with Google, Samsung or Apple.
These names are used only to describe compatibility.

---

Made by **Azizul Hakim Rayyan** · [Portfolio](https://azizulhakimrayyan.github.io) · [LinkedIn](https://www.linkedin.com/in/azizulhakimrayyan)
