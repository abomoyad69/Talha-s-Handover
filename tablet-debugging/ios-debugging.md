# iOS Debugging Guide

## Overview
There are two ways to debug iOS applications: the easy way using Mac or the harder way using Windows.

## Prerequisites
**Enable Web Inspector on your iOS device (iPad):**
- Go to Settings > Safari > Advanced
- Toggle on "Web Inspector"

---

## Method 1: Debugging with Mac (Recommended)

**Requirements:**
- Any Mac device (not too old)
- We've successfully used an old MacBook Pro

**Steps:**
1. Enable development mode/menu in Safari
   - Open Safari > Preferences > Advanced
   - Check "Show Develop menu in menu bar"
2. Connect your iOS device via USB
3. Open Safari and check the Develop menu
4. Select your device and view available web pages

---

## Method 2: Debugging with Windows

**Steps:**

1. **Install iTunes**
   - Download and install from Apple's website

2. **Install remotedebug-ios-webkit-adapter globally**
   ```bash
   npm install remotedebug-ios-webkit-adapter -g
   ```

3. **Open PowerShell as Administrator**

4. **Set execution policy**
   ```powershell
   Set-ExecutionPolicy RemoteSigned -scope CurrentUser
   ```

5. **Install Scoop package manager**
   ```powershell
   iwr -useb get.scoop.sh | iex
   ```

6. **Add extras bucket to Scoop**
   ```bash
   scoop bucket add extras
   ```

7. **Install ios-webkit-debug-proxy**
   ```bash
   scoop install ios-webkit-debug-proxy
   ```

8. **Clone the ios-webkit-debug-proxy repository**
   ```bash
   git clone https://github.com/google/ios-webkit-debug-proxy.git
   ```

9. **Navigate to the cloned directory and run autogen**
   ```bash
   cd ios-webkit-debug-proxy
   .\autogen.sh
   ```

10. **Start the remote debug adapter**
    ```bash
    remotedebug_ios_webkit_adapter --port=9000
    ```

11. **Configure Chrome DevTools**
    - Open Chrome and navigate to `chrome://inspect`
    - Click "Configure" and add `localhost:9000`
    - Your iOS device should appear in the list

---

## Notes
- The Windows method was tested and working at the time of writing
- Ensure your iOS device is connected via USB and trusted on your computer
- Keep iTunes running in the background when debugging on Windows

---

## Raw Steps (Original Notes)

```
I wrote a guide a while ago and it was working fine:

1- download itunes
2- npm install remotedebug-ios-webkit-adapter -g
3- open powershell as admin
4- Set-ExecutionPolicy RemoteSigned -scope CurrentUser
5- iwr -useb get.scoop.sh | iex
6- scoop bucket add extras
7- scoop install ios-webkit-debug-proxy
8- git clone https://github.com/google/ios-webkit-debug-proxy.git
9- cd in it and .\autogen.sh
10- remotedebug_ios_webkit_adapter --port=9000
11- add configure to inspect
```