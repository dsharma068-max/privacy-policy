# Privacy Policy - WIFICAMNVR

Effective date: 25 December 2026

WIFICAMNVR is an IP camera surveillance app developed by Deepak Sharma that
connects to IP cameras and servers **you** configure and stores recordings on
your own device.

## Data the developer collects
**None.** WIFICAMNVR has no analytics, no advertising, no crash reporting SDK,
and no developer-operated backend servers. Nothing is sent to the developer.

## Data the app handles on your device
- **Camera streams** (video, and audio if your camera sends it) are received
  from IP cameras you configure, decoded locally, analyzed on-device for motion
  and object detection (OpenCV and MediaPipe Tasks Vision), and shown or
  recorded at your request.
- **Recordings** are saved to your device (for example `Movies/Wificamnvr` via
  MediaStore, a folder you choose, or the app's private storage queue until
  uploaded). They remain until you or the storage-retention setting deletes them.
- **Uploads** happen **only** if you explicitly enable and configure a
  destination: your own Google Drive account, a folder you pick, your own
  WebDAV server, or your own VPS server (recorded clips and/or optional live
  substream push). Credentials and data are sent only to the destination you
  configure.
- **Camera/server credentials and settings** are stored only on this device.
  Camera passwords are encrypted using the Android Keystore.
- **Settings password** is stored only as a salted PBKDF2-HMAC-SHA256 hash on
  this device.
- **Biometric (fingerprint / face / screen lock)** is used only through
  Android's system `BiometricPrompt` to authorize a settings-password reset.
  WIFICAMNVR never reads, processes, or stores biometric data.

## Permissions and why they are used
- **Internet / network state / Wi-Fi state / change network & Wi-Fi state /
  local network (`ACCESS_LOCAL_NETWORK`)**: discover, connect to, and maintain
  reliable streams from your IP cameras and upload servers you configure.
- **Wi-Fi multicast (`CHANGE_WIFI_MULTICAST_STATE`)**: discover ONVIF cameras
  on your local Wi-Fi network.
- **Foreground service (`connectedDevice`) / wake lock / boot completed**:
  keep 24/7 recording and monitoring active while the app is in the background
  and automatically resume after a device restart or app update.
- **Notifications**: a silent, minimum-importance ongoing notification is
  required by Android while the foreground service runs. No runtime
  notification permission (`POST_NOTIFICATIONS`) is requested, and no clip or
  error alerts are shown.
- **Biometric (`USE_BIOMETRIC`)**: system prompt for settings-password reset.

## Data retention and deletion
You can delete individual recordings or clear all recordings inside the app or
from your device's file manager/gallery. Automatic ring-buffer retention
removes old clips according to your storage-limit and keep-days settings.
Uninstalling the app removes all app-private data, credentials, and settings.

## Sharing
WIFICAMNVR shares data only with destinations **you** explicitly configure.
It never sells user data and never transmits data to the developer or
advertisers. Third-party destinations (such as Google Drive, WebDAV, or a
self-hosted VPS) are governed by those services' own terms and privacy policies.

## Security
- HTTPS is enforced for Google API endpoints (`google.com`, `googleapis.com`).
- Local IP cameras typically use plain RTSP/HTTP protocols on your private LAN.
- Cloud backup and device-to-device transfer exclude app-private preferences,
  databases, and files so local credentials are not copied off-device.

## Children
WIFICAMNVR is a general-purpose security utility and is not directed at children.

## Changes
Updates to this privacy policy are published with app releases.

## Contact
Developer: Deepak Sharma
*supportdsharma068@gmail.com*
