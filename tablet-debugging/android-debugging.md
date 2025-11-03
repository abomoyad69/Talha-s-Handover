# Android Debugging Guide

## Overview
Debugging on Android is much easier than iOS. The process is straightforward and works on any computer with a Chromium-based browser.

---

## Steps

1. **Enable USB Debugging on your Android device**
   - Go to Settings > About Phone
   - Tap "Build Number" 7 times to enable Developer Options
   - Go to Settings > Developer Options
   - Enable "USB Debugging"

2. **Connect your device to your PC via USB**

3. **Authorize the connection**
   - A popup will appear on your Android device: "Allow USB debugging?"
   - Check "Always allow from this computer"
   - Tap "OK"

4. **Open the inspect page in your browser**
   - **Microsoft Edge:** `edge://inspect/#devices`
   - **Google Chrome:** `chrome://inspect/#devices`

5. **Wait for devices to appear**
   - After a few moments, your connected device will appear
   - You'll see a list of available web pages and WebViews
   - Click "inspect" next to any page to open DevTools

---

## Browser Support
Any Chromium-based browser works:
- Microsoft Edge (Personal Favorite)
- Google Chrome

---

## Troubleshooting
- If your device doesn't appear, try unplugging and reconnecting the USB cable or try another cable
- Make sure you approved the "Allow USB debugging" prompt on your device
- Ensure your device is set to "File Transfer" or "MTP" mode, not "Charging only"

---

## Raw Steps (Original Notes)

```
Debugging at android is much easier than ios, you just enable usb debugging and connect your device to your pc and once you click the allow from this device security measure, you can go and open your and chromeium browser, I use edge and I open:

    - Edge visit this link: edge://inspect/#devices
    - Chrome visit this link: chrome://inspect/#devices

Wait a bit and you should see your web html pages appearing so you can inspect theme
```