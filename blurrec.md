# Privacy Policy — BlurRec

**Effective Date:** November 28, 2026  
**Last Updated:** November 30, 2026  
**Product:** BlurRec — Local Screen Recorder (Chrome Extension, Manifest V3)  
**Support Email:** [conghiep1810@gmail.com](mailto:conghiep1810@gmail.com)

BlurRec is built as a **100% local-first** screen recorder, privacy redaction tool, audio mixer, and studio video editor. Your recordings, audio tracks, webcam feeds, and browsing activity stay strictly on your own device.

---

## 1. Zero Media Uploads & Zero Telemetry
- **Local-Only Media Processing:** All tab, window, screen, microphone, system audio, and webcam streams are captured and processed exclusively on your device using native browser APIs (`MediaRecorder`, `Web Audio API`, `Canvas`, and `WebCodecs`).
- **Local-Only Storage:** Video recording chunks and session metadata are written directly to your browser's local `IndexedDB` (`unlimitedStorage`). BlurRec **never** uploads, transmits, proxies, or stores your video, audio, screenshots, or DOM content on any external server.
- **No Accounts or Tracking:** BlurRec requires no user account, no sign-in, no cookies, no analytics SDKs, and no tracking pixels.

## 2. Chrome Extension Permissions Usage
BlurRec requests only the minimum 6 Manifest V3 permissions required for local screen recording:
- `tabCapture`: Captures video and audio of the active browser tab only when you explicitly start a Tab recording.
- `desktopCapture`: Invokes Chrome's native screen/window picker only when you explicitly start a Window or Screen recording.
- `offscreen`: Runs a local Manifest V3 Offscreen Document so `MediaRecorder` and `AudioContext` continue recording reliably after the extension popup closes.
- `storage`: Saves your local recording preferences (`chrome.storage.local`), active recording session state (`chrome.storage.session`), and optional offline Pro license receipt (`chrome.storage.local`).
- `activeTab`: Injects the CSS-isolated Shadow DOM Floating HUD, Click-to-Blur Privacy Redaction picker, and Live Annotation overlay onto the tab you explicitly choose to record.
- `unlimitedStorage`: Permits `IndexedDB` to store large local recording chunks for long (60+ minute) sessions and real-time crash recovery without premature browser quota eviction.

## 3. Optional BlurRec Pro License Verification
- Free core features operate **100% offline** with zero network requests.
- If you voluntarily enter a **BlurRec Pro** license key, the extension makes a single HTTPS request to our merchant of record, **Lemon Squeezy** (`https://api.lemonsqueezy.com/v1/licenses/*`), sending only your license key and a non-identifying device instance label to validate purchase authenticity.
- The validation receipt is cached locally in `chrome.storage.local` so Pro features work offline, with silent background re-validation at most once every 14 days when an internet connection is available.
- No recordings, browsing history, or personally identifiable content are ever included in license verification requests.

## 4. Data Retention & Deletion
- You have complete control over all local data. Deleting a recording inside **BlurRec Studio** immediately purges both its metadata and all binary video chunks from `IndexedDB`.
- Uninstalling BlurRec from Chrome permanently removes all locally stored `IndexedDB` recordings and `chrome.storage.local` preferences from your browser profile.

## 5. Contact
If you have questions regarding this Privacy Policy or BlurRec's local-first security architecture, please contact us at:

[conghiep1810@gmail.com](mailto:conghiep1810@gmail.com)
