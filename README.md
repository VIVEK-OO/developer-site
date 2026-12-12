# Developer Website (Google Play Console Ready)

Minimalist, macOS-inspired static developer website for your Android + Mac companion app.

## Files
- `config.js` — **Edit this single file** to set your confirmed `appName`, `developerName`, `supportEmail`, `websiteDomain`, and store/download links.
- `index.html` — Minimalist landing page with interactive Mac window preview, features, setup steps, privacy summary, and developer info.
- `privacy.html` — Play-Store-ready Privacy Policy covering local-only peer-to-peer architecture and Android permissions (`SMS`, `NotificationListenerService`, `CAMERA`, screen projection/accessibility, mDNS/BLE).
- `support.html` — Developer support contact, FAQ, and system requirements.
- `terms.html` — Terms of Use.
- `styles.css` & `app.js` — Zero-dependency styling (system SF-style fonts, light/dark mode) and config binding.

## Local Preview
Run from the workspace root:
```sh
python3 -m http.server 8080 -d developer-site
```
Then open `http://localhost:8080`.

## Google Play Console URLs
After deploying the `developer-site/` folder to Cloudflare Pages, Vercel, Netlify, or GitHub Pages:
- **Developer Website:** `https://yourdomain.com/`
- **Privacy Policy URL:** `https://yourdomain.com/privacy.html`
- **Support / Help URL:** `https://yourdomain.com/support.html`
- **Support Email:** Matches `supportEmail` in `config.js` (also use a real monitored email address for Google Play verification).

## Versioned downloads

Deploy the matching Mac DMG and Android APK together with the site. For 1.0.10, place them at
`downloads/BridgeMac-macOS-1.0.10.dmg` and `downloads/BridgeMac-Android-1.0.10.apk`.
Build the Mac app with `./mac/build_app.sh` and Android with `cd android && ./gradlew :app:assembleRelease`.
Use a Developer ID–signed, notarized Mac disk image and a signed Android release APK for public distribution.
Existing paired installations can scan a new QR code after updating both apps to enable encrypted sessions.

## Public-release checks

- Build Android with the existing release signing key. Verify both a clean installation and an in-place upgrade from the last website APK.
- For public Mac distribution, set `BRIDGEMAC_PUBLIC_RELEASE=1`, `BRIDGEMAC_SIGNING_IDENTITY` to the Developer ID Application identity, and `BRIDGEMAC_NOTARY_PROFILE` to a saved `notarytool` Keychain profile before running `./mac/build_app.sh`. Publish the stapled DMG.
- Test the downloaded builds on a Mac user account with no BridgeMac Keychain entries and an Android installation with no pairing record. Use each Mac’s fresh QR code and verify a second, independently paired device pair can connect while the first pair stays connected.
- Check Intel and Apple Silicon Macs, first launch after downloading, Local Network and Firewall prompts, incorrect and expired invitations, Disconnect, Forget Mac, and reconnect after changing networks.
- Pairing uses local TCP port 8766 on Mac and the connected session uses TCP port 8765 on Android. Devices need a reachable local path over Wi-Fi or USB tethering. Use a private Wi-Fi network when a guest network blocks device-to-device connections.
