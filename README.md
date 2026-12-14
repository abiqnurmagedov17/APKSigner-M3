# APK Signer (Material 3 Fork)

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Latest release](https://img.shields.io/github/v/release/abiqnurmagedov17/APKSigner-M3)

A modern Android app to sign and install APKs and split APK bundles (APKS/XAPK/APKM/ASPK) with custom or debug keystores, wrapped in a Material 3 Expressive interface.

> 💡 **About This Project**: This repository is a Material 3 UI fork of [AbdurazaaqMohammed/APKSigner](https://github.com/AbdurazaaqMohammed/APKSigner), which itself is a fork/port based on [MuntashirAkon/apksig-android](https://github.com/MuntashirAkon/apksig-android).

**[⬇️ Download the latest release](https://github.com/abiqnurmagedov17/APKSigner-M3/releases/latest)**

---

## 📱 Screenshots

<p float="left">
  <img src="docs/screenshots/sign.png?v=2" width="30%" />
  <img src="docs/screenshots/history.png?v=2" width="30%" />
  <img src="docs/screenshots/settings.png?v=2" width="30%" />
</p>

---

## ✨ Features

* 🎨 **Material 3 Expressive UI**: Dynamic color, expressive shapes and motion, light/dark/system themes, and a clean Sign / History / Settings layout.
* ✍️ **Complete signature schemes**: V1, V2, V3, and V4 signing with RSA, EC, and DSA keys.
* 📦 **Split APK bundles**: Extracts, signs, and repacks `.apks`, `.xapk`, `.apkm`, `.aspk`, and `.zip` bundles, keeping splits, metadata, and OBB files intact.
* 🛠️ **XAPK manifest auto-repair**: Re-signed XAPK files get a completed `manifest.json` (split list, config splits, OBB expansions, total size, base APK metadata) and a normalized layout, so third-party installers accept them.
* 📲 **Built-in installer**: Install single APKs, loose split APKs, and bundles directly from the app, with split filtering by ABI/density/locale, install progress for bundles, and automatic repair for bundles that fail with alignment errors.
* 💾 **OBB support on modern Android**: XAPK expansion files are placed into `Android/obb/<package>/` after installation, including on Android 11+ where that folder is normally locked.
* 🔐 **Every key format**: Built-in debug key, or your own PKCS12/PFX, JKS, JCEKS, BKS, UBER, BCFKS, PEM, and DER/PK8 + certificate keys.
* 🔑 **Key generator**: Create new JKS, PKCS12, BKS, or pk8 + x509.pem signing keys right in Settings, with your choice of algorithm, alias, password, key size, validity, and certificate identity.
* 🕘 **Signing history**: Results show the real app name and icon of the signed app, and can be installed or deleted from the History tab.
* 🌍 **7 languages**: System, Bahasa Indonesia, English, Español, 日本語, العربية, and 中文 — applied across the whole app.
* 🔄 **Update checker**: Checks GitHub releases on launch or manually, shows release notes, and downloads and installs updates in-app with SHA-256 verification.
* 📋 **Detailed errors**: Signing and install failures show clear, localized error messages.

---

## 🚀 Usage

**Signing**

1. **In the app**: Open the Sign tab, tap **Choose APK file**, and pick an APK or bundle. Your active key is used right away.
2. **Share menu**: Share a file from any file manager and choose **Sign**.
3. **Open with**: Tap a file in your file manager and choose **Sign**.

**Installing**

1. **In the app**: Tap **Install APK / APKS / XAPK / APKM** on the Sign tab, or install a previous result from History.
2. **Share / Open with**: Choose **Install** instead of Sign.

Set up your active key, signature schemes, theme, and language in Settings. The built-in debug key works out of the box; add your own keystore or generate a new key under **Key Management**.

> ⚠️ **Note**: Some apps implement signature verification or anti-tamper mechanisms. Re-signing such apps may cause them to crash on startup. Also, an app signed with a different key cannot update an existing installation signed with another key — uninstall the old version first.

---

## 📋 Requirements

* Android 8.0 (API 26) or newer.
* "Install unknown apps" permission for APK Signer if you want to install packages and OBB files from the app.

---

## 🛠️ Credits & Open Source Projects

⭐ **[Android port of apksig library](https://github.com/MuntashirAkon/AndroidPortOfApksig)** by [MuntashirAkon](https://github.com/MuntashirAkon) to sign APKs (base upstream project)

* **[APKSigner](https://github.com/AbdurazaaqMohammed/APKSigner)** by [Abdurazaaq Mohammed](https://github.com/AbdurazaaqMohammed) (direct upstream repository)
* **[Bouncy Castle](https://www.bouncycastle.org/)** for keystore formats and cryptography
* **Apache Commons Compress**
* **[PseudoApkSigner](https://github.com/Aefyr/PseudoApkSigner)** by Aefyr for backup signing on older Android versions
* **AmbilWarna Color Picker**
* **android-filepicker** by Angad Singh for file picker on older Android versions

---

## 📜 Repository Links

* **Current Fork (M3)**: [abiqnurmagedov17/APKSigner-M3](https://github.com/abiqnurmagedov17/APKSigner-M3)
* **Upstream Fork**: [AbdurazaaqMohammed/APKSigner](https://github.com/AbdurazaaqMohammed/APKSigner)
* **Original Base Repository**: [MuntashirAkon/apksig-android](https://github.com/MuntashirAkon/apksig-android)
