# APK Signer (Material 3 Fork)

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)

A simple, modern Android application to sign APKs and split APKs (APKS/XAPK) with custom or debug keystores.

> 💡 **About This Project**: This repository is a Material 3 UI fork of [AbdurazaaqMohammed/APKSigner](https://github.com/AbdurazaaqMohammed/APKSigner), which itself is a fork/port based on [MuntashirAkon/apksig-android](https://github.com/MuntashirAkon/apksig-android).

---

## 📱 Screenshots

<p float="left">
  <img src="https://i.ibb.co.com/zTGLPZXz/Screenshot-2026-08-06-11-37-06-720-io-github-abdurazaaqmohammed-apksigner.jpg" width="30%" />
  <img src="https://i.ibb.co.com/G3Nh7kJv/Screenshot-2026-08-06-11-37-13-167-io-github-abdurazaaqmohammed-apksigner.jpg" width="30%" />
  <img src="https://i.ibb.co.com/x881Pj0Y/Screenshot-2026-08-06-11-37-16-667-io-github-abdurazaaqmohammed-apksigner.jpg" width="30%" />
</p>

---

## ✨ Features & Enhancements

* 🎨 **Material Design 3 (M3) Expressive UI**: Clean interface with dynamic bottom navigation bar and theme-adaptive colors.
* ✍️ **Comprehensive Signing Options**: Supports V1, V2, V3, and V4 signature schemes.
* 📦 **Split APK Support**: Automatically extracts, signs, and repacks `.apks` and `.xapk` files.
* 🔐 **Custom Keystore Support**: Easily switch between the built-in debug key or your own custom keystores (`.jks`, `.keystore`, `.p12`, etc.).
* 📋 **Built-in Error Logger**: View and copy detailed error logs directly from the app if a signing task fails.

---

## 🚀 Usage

There are 3 ways to sign an APK:

1. **Launcher**: Open the app, press **Select APK File**, and choose your file(s).
2. **Share Menu**: Share an APK/XAPK/APKS file from any file manager and select **APK Signer**.
3. **Open With**: Tap the file in your file manager and choose **APK Signer** from the open-with options.

> ⚠️ **Note**: Some apps implement signature verification or anti-tamper mechanisms. Re-signing such apps may cause them to crash on startup.

---

## 🛠️ Credits & Open Source Projects

⭐ **[Android port of apksig library](https://github.com/MuntashirAkon/AndroidPortOfApksig)** by [MuntashirAkon](https://github.com/MuntashirAkon) to sign APKs (Base upstream project)

* **[APKSigner](https://github.com/AbdurazaaqMohammed/APKSigner)** by [Abdurazaaq Mohammed](https://github.com/AbdurazaaqMohammed) (Direct upstream repository)
* **Apache Commons Compress**
* **[PseudoApkSigner](https://github.com/Aefyr/PseudoApkSigner)** by Aefyr for backup signing on older Android versions
* **AmbilWarna Color Picker**
* **android-filepicker** by Angad Singh for file picker on older Android versions

---

## 📜 Repository Links

* **Current Fork (M3)**: [abiqnurmagedov17/APKSigner-M3](https://github.com/abiqnurmagedov17/APKSigner-M3)
* **Upstream Fork**: [AbdurazaaqMohammed/APKSigner](https://github.com/AbdurazaaqMohammed/APKSigner)
* **Original Base Repository**: [MuntashirAkon/apksig-android](https://github.com/MuntashirAkon/apksig-android)
