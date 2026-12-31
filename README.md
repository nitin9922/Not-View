# NOT VIEW — Smart Privacy Shield

**Use your PC or laptop without worrying about someone suddenly walking up behind you.**

NOT VIEW is a lightweight, minimalist privacy tool that connects your Android phone and Windows PC over your local Wi-Fi or mobile hotspot. Place your phone near your doorway or desk—the moment someone approaches, it silently alerts your PC to **minimize your screen** or **show a private notification** automatically.

---

## Why I Built This (The Problem)

Whether you are studying, working on a private project, browsing, or watching a movie on your laptop or PC, it is stressful to keep checking over your shoulder to see if someone is coming. 

NOT VIEW solves this problem simply and privately using the smartphone you already own. No expensive hardware, no complicated setup, and no need to type IP addresses.

---

## Key Features

* **Instant Auto-Connect:** Just open both apps on the same Wi-Fi or mobile hotspot—they find each other automatically.
* **Minimize Screen (`Win + D`):** Instantly hides all open windows the moment movement is detected.
* **Private Notification:** Get a clean corner popup and a soft alert sound on your PC (you can turn either or both options on/off).
* **Works With Screen Off:** Keeps protecting your privacy even when your phone screen is locked.
* **100% Offline & Local:** Works strictly on your local network. Zero data is ever sent to the internet.
* **Clean, Minimal Design:** Simple black-and-white interface that anyone can understand and use in seconds.

---

## Download

Go to the **[Releases](https://github.com/nitin9922/NOT-VIEW/releases)** page on the right side and download both files:
1. **`NOT-VIEW.apk`** (for your Android phone)
2. **`NOT VIEW.exe`** (for your Windows PC — no Python installation required)

---

## Step-by-Step Setup Guide

### Part 1: Install on Android Phone
1. Download **`NOT-VIEW.apk`** onto your phone and tap it to open.
2. If your phone asks for permission to install from this source, tap **Settings** and turn on **Allow from this source**.
3. If you see a **Google Play Protect** popup, tap **More details → Install anyway** *(see the Safety section below for why this appears)*.
4. Open **NOT VIEW** and allow the requested **Microphone** and **Notification** permissions.
5. **Important (To keep it working when the screen is off):**
   * Long-press the **NOT VIEW** app icon → tap **App info**.
   * Go to **Battery** (or **Battery usage**) → select **Unrestricted** (or **No restrictions**).

### Part 2: Run on Windows PC
1. Download **`NOT VIEW.exe`** on your Windows 10 or 11 PC and double-click it to open. *(You don't need to install anything else.)*
2. If Windows shows a blue **Windows protected your PC** popup, click **More info → Run anyway**.
3. When **Windows Defender Firewall** pops up, check **both** **Private networks** and **Public networks**, then click **Allow access**.
4. Choose your preferred action on the PC screen:
   * **Minimize Screen (`Win + D`)**
   * **Notify Me (Popup + Sound)**

### Part 3: How to Use
1. Connect your phone and PC to the **same Wi-Fi network**, or turn on your **phone's mobile hotspot** and connect your PC to it.
2. Open **NOT VIEW** on your PC (it will say `WAITING FOR DEVICE`).
3. Place your phone on a table or shelf and **point the bottom edge (speaker side) toward the area where movement will happen** (for example, your room door).
4. Keep your phone's **Media Volume** high.
5. Tap **START SCANNING** on your phone and step back for 2 seconds while it calibrates.
6. Your PC will automatically switch to **`CONNECTED`**. You can now lock your phone screen and relax!

---

## Is It Safe? (Important Notes)

Because NOT VIEW is built by an independent developer and not published through paid app stores, your phone and PC may show standard security warnings. **Both apps are 100% safe and contain no viruses, trackers, or ads.**

* **Why does Google Play Protect show a warning?**
  Google automatically warns users about any APK downloaded outside the official Google Play Store because the developer hasn't paid for a Play Store publisher verification.
* **Why does the mobile app ask for Microphone permission?**
  The app only uses your phone's built-in hardware for its scanning feature to detect nearby movement. **It does NOT record, listen to, save, or upload your voice or conversations.**
* **Why does Windows Firewall ask for permission?**
  Your phone needs to send a local alert signal to your PC over Wi-Fi or your hotspot. Allowing Firewall access on **Private and Public networks** lets that local signal pass through. **No internet connection is used, and no data leaves your room.**
* **Why does Windows SmartScreen pop up?**
  Windows flags any new `.exe` file that does not have a paid commercial digital certificate.

---

## Connect With the Developer

If you found this project helpful, feel free to star the repository and connect with me:

* **Follow Developer:** [Add Your Instagram / YouTube / LinkedIn Link Here](https://your-link-here.com)
