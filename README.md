# RCPriceCheck

[![Latest release](https://img.shields.io/github/v/release/IjonTichy1970/RCPriceCheck-Release?label=latest&sort=semver)](https://github.com/IjonTichy1970/RCPriceCheck-Release/releases/latest)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](#installing-sideload)
[![Downloads](https://img.shields.io/github/downloads/IjonTichy1970/RCPriceCheck-Release/total?label=downloads)](https://github.com/IjonTichy1970/RCPriceCheck-Release/releases)
[![License: MIT](https://img.shields.io/github/license/IjonTichy1970/RCPriceCheck-Release)](LICENSE)

**RCPriceCheck** keeps an eye on your **Royal Caribbean** and **Celebrity Cruises**
bookings and re-checks **cabin fares** and **add-ons / shore excursions** against
what you actually paid. When a price drops, it lets you know — so you have time to
re-fare or rebook and pocket the difference.

> ⚓ **Unofficial app** by R'Lyeh Technologies. Not affiliated with, endorsed by, or
> connected to Royal Caribbean Group, Royal Caribbean International, or Celebrity
> Cruises. Provided as-is; use at your own risk.

**Learn more:** [What RCPriceCheck does, in detail →](https://rlyehtech.com/rc-price-check.html)

---

## ⬇️ Download

### **[➜ Get the latest APK](https://github.com/IjonTichy1970/RCPriceCheck-Release/releases/latest)**

Open the link, download the **`.apk`** asset, then open it on your Android phone to
install. Also mirrored at **[rlyehtech.com/downloads](https://rlyehtech.com/downloads/)**.

**Requires Android 7.0 (Nougat) or newer.**

---

## Two ways to get RCPriceCheck

| Channel | Who it's for | How |
| --- | --- | --- |
| **Google Play — closed testing** | Invited testers | Join the testing program, then install from the Play Store (Play handles your updates). |
| **Sideload (this repo)** | Anyone | Download the APK below and install it yourself; the app keeps itself up to date. |

Both channels ship the **same signed build**, so you can switch between them without
reinstalling.

---

## Installing (sideload)

1. On your Android phone, open the
   **[latest release](https://github.com/IjonTichy1970/RCPriceCheck-Release/releases/latest)**
   and download the **`.apk`** file.
2. The first time, Android will ask whether to allow **installing unknown apps** from
   your browser or Files app — allow it for that app.
3. Open the downloaded **`.apk`** and tap **Install**.
4. Launch RCPriceCheck and sign in to your Royal Caribbean and/or Celebrity account.

> Your phone may warn you about installing an app from outside the Play Store — that's
> the standard sideload prompt. See [Is it safe?](#is-it-safe) for how the app protects
> you against tampered downloads.

---

## Updates take care of themselves

Sideloaded builds quietly check this repo for a newer release (no more than once every
few hours). When one's available, the app offers a one-tap
**download → verify → install**.

Prefer to stay in control? Flip **Settings → Updates** to *notify-only* and the app will
simply open the release page in your browser instead of installing anything itself.

*(Installed from Google Play instead? Play manages your updates and the in-app updater
stays out of the way automatically.)*

---

## Is it safe?

- **Same signing key as Google Play.** The APK here is the exact **Play-signed** build
  Google distributes. A Play install and a sideload install are interchangeable — you can
  update one over the other without uninstalling or losing your data.
- **Verified before every update.** Before installing an update, the app checks the new
  APK against the release's **SHA-256 digest** *and* confirms its **signing certificate**
  matches the copy already on your phone. Android enforces that signature match at install
  time too, so a tampered or differently-signed APK simply won't install over your app.
- **Open release channel.** This release repository is public and **MIT-licensed**, and
  the app is published by a **verified Google Play developer** (R'Lyeh Technologies).

---

## Privacy

Your cruise-line credentials are stored **encrypted on your device** and used only to
talk to Royal Caribbean and Celebrity on your behalf. Full details are in the
**[Privacy Policy](https://rlyehtech.com/rcpricecheck.html)** (also linked from the app's
About screen).

---

## Help & feedback

Hit a bug or have a request? Email **[rcpricecheck@rlyehtech.com](mailto:rcpricecheck@rlyehtech.com)**.

---

## About

Made by **[R'Lyeh Technologies](https://rlyehtech.com)** — indie Android apps for travelers.
More about the app: **[rlyehtech.com/rc-price-check.html](https://rlyehtech.com/rc-price-check.html)**.

Credit to the reference implementation
**[jdeath/CheckRoyalCaribbeanPrice](https://github.com/jdeath/CheckRoyalCaribbeanPrice)**,
which maps out the Royal Caribbean price API this app builds on.

Released under the [MIT License](LICENSE).
