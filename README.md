# 📱 Scanner App

A smart Android-based Scanner Application that allows users to scan documents and dynamically send data to a custom server using configurable network settings.

---

## 🚀 Features

* 📄 **Document Scanning** – Capture documents using camera
* ✂️ **Auto Edge Detection** – Detects paper boundaries automatically
* 🖼️ **Image Enhancement** – Improves scanned image quality
* 📤 **Data Sending** – Send scanned data to a server
* ⚙️ **Server Settings** –
Users can manually configure:

  * 🌐 IP Address
  * 🔌 Port Number
    This removes hardcoded server dependency and adds flexibility
* 🤖 **ML Kit Integration** – Uses Google ML Kit for scanning accuracy
* 📱 **User-Friendly UI** – Clean interface with top-right settings access

---

## 🆕 Recent Updates

* ✅ Added **Settings Button (Top Right Corner)**
* ✅ Implemented **Dynamic IP & Port Configuration**
* ✅ Removed hardcoded server values
* ✅ Improved UI layout (no overlap with navigation/header)

---

## 🛠️ Tech Stack

* **Language:** Kotlin
* **IDE:** Android Studio
* **Libraries:**

  * Google ML Kit (Document Scanner)
  * Google ML Kit (Text Recognition)
* **Networking:** Custom API integration using IP & Port

---

## ⚙️ How Server Configuration Works

1. User clicks **Settings (⚙️ icon at top right)**
2. Enters:

   * IP Address (e.g., 192.168.1.1)
   * Port (e.g., 3000)
3. Settings are saved locally
4. App sends scanned data to the configured server

---

## 📦 APK Installation Guide

1. Download the APK file (`app-release.apk`)
2. Transfer it to your Android device
3. Enable:

   * `Settings > Security > Install Unknown Apps`
4. Tap the APK file
5. Click **Install**

---

## 🔐 Permissions Required

* 📷 Camera – For scanning documents
* 💾 Storage – To save scanned files
* 🌐 Internet – To send data to server

---

## 🧠 How It Works

1. User scans document
2. App processes and enhances image
3. User-configured server settings are applied
4. Data is sent to the specified IP & Port

---

## ⚠️ Notes

* Ensure the server IP & Port are reachable
* Both devices should be on the same network (if local server)

---

## 🔮 Future Improvements

* PDF export support
* OCR (Text Recognition)
* Server connection testing feature
* Auto-detect local server

---

## 👨‍💻 Developer

**Muneer Ahmed Quadri**
Computer Science Student | AI Engineer

---