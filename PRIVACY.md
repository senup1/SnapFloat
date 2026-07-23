# Privacy Policy

**Last updated:** July 2026

SnapFloat is a macOS screenshot utility that captures regions of your screen and displays them as floating windows on your device. This policy explains how SnapFloat handles your data.

---

## Screen Recording

SnapFloat uses macOS Screen Recording permission (via Apple's ScreenCaptureKit framework) solely to capture a still image or live feed of a user-selected region of the screen. This happens only when you explicitly trigger a capture using the keyboard shortcut or menu bar button.

**Collection:** SnapFloat does not collect screen recording data. The captured image is held in memory on your device and rendered directly into a floating window for your personal use.

**Use:** The captured image is used only to display a floating reference window on your screen. It is never analyzed, indexed, uploaded, or processed for any purpose other than display and the optional on-device text recognition described below.

**Disclosure:** Screen recording data is never disclosed, shared, or transmitted to any person, company, or server. SnapFloat makes no network requests of any kind.

**Sharing:** No screen data is shared with any third parties. SnapFloat has no third-party SDKs, analytics, advertising, or crash reporting integrations.

**Retention:** Captured images are held in memory only for as long as the corresponding floating window is open. When you close a floating window, the image is released from memory immediately. No screen data is ever written to disk automatically by SnapFloat. If you choose to save a capture as a PNG file, that is an explicit, user-initiated action using a standard macOS save dialog — the file is written to a location you choose and is not accessible to SnapFloat after saving.

---

## Text Recognition (OCR)

SnapFloat includes an optional Scan Text feature that extracts text from a floating screenshot using Apple's Vision framework. This processing is performed entirely on-device. No image data or recognized text is transmitted anywhere or stored beyond your session.

---

## Analytics and Crash Reporting

SnapFloat does not use any analytics, telemetry, or crash reporting services. No usage data of any kind is collected or transmitted.

---

## Third-Party Services

SnapFloat does not integrate with any third-party services, SDKs, or APIs. There are no advertising networks, tracking pixels, or external data processors involved.

---

## Data Storage

SnapFloat stores only your app preferences (keyboard shortcut, appearance settings, launch-at-login preference) using macOS's standard UserDefaults system. This data never leaves your device and is not accessible to anyone other than you.

---

## Changes

This privacy policy may be updated occasionally to reflect changes in the app. The latest version is always available on this page.

---

## Contact

If you have questions about this privacy policy, please open an issue at https://github.com/senup1/SnapFloat
