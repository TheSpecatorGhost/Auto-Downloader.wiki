# Auto Downloader V2.3.0 Update Log

V2.3.0 brings several new features focused on making Auto Downloader easier to use, safer, and more convenient for managing your Minecraft files.

---

## 🔄 Modrinth Update Checker

Auto Downloader can now check supported Modrinth downloads for newer versions.

When an update is available, you will see a new **Modrinth Updates** screen where you can choose what you want to do.

You can:

* **Update** the file to the newer version.
* **Ignore** the available update.
* Pause and resume an update while it is downloading.

After a successful update, Auto Downloader will automatically update the saved download information for you.

Currently, the update checker is designed for:

* Minecraft **1.20.1**
* **Fabric**
* Release and Beta versions

---

## 📥 New Compatibility Inbox

V2.3.0 adds a new **Inbox** to help warn you about mods that may not support your Minecraft version.

After downloading a mod, Auto Downloader can check the compatibility information provided by the mod.

If a mod may not support Minecraft **1.20.1**, it can appear inside your Inbox.

From the Inbox, you can choose:

* **Delete** — Remove the mod.
* **Disable** — Keep the mod but stop Minecraft from loading it.
* **Ignore** — Keep the mod and dismiss the warning.

This makes it easier to find potentially incompatible mods before they cause problems when starting Minecraft.

---

## 📸 Configuration Snapshots

You can now create **Snapshots** of your Auto Downloader file list.

Snapshots are useful if you want to save your current setup before making changes.

You can:

* Create a snapshot.
* View your saved snapshots.
* Restore an older snapshot.
* Delete snapshots you no longer need.

> Snapshots save your **Auto Downloader configuration/file list**. They are not a backup of your entire Minecraft folder.

---

## ⏯️ Pause & Resume Downloads

Downloads are now easier to control.

You can now:

* **Pause** an active download.
* **Resume** a paused download.
* **Remove** a download you no longer want.

This is especially useful for larger files or slower internet connections.

---

## 📁 Custom Download Folders

V2.3.0 adds support for **Custom** download locations.

This allows supported configurations to place files into a specific folder inside your Minecraft directory instead of only using the normal Mods, Resource Packs, Shader Packs, or Data Packs locations.

For safety, custom downloads are still restricted to folders inside your Minecraft directory.

---

## 🔐 SHA-512 Support

Auto Downloader now supports **SHA-512** checksums in addition to SHA-256.

Checksums are used to verify that the file you downloaded is exactly the file that was expected.

You do not need to change your existing configuration just because of this update.

Existing SHA-256 downloads will continue to work.

---

## 🦠 Improved VirusTotal Protection

VirusTotal scanning has been improved in V2.3.0.

When VirusTotal protection is enabled, Auto Downloader continues to check files before allowing them to be installed.

The new version also handles cancelled or interrupted downloads more reliably.

---

## ⏱️ Better Protection Against Stuck Downloads

Downloads that stop responding for too long can now be stopped automatically instead of remaining stuck forever.

This should make Auto Downloader more reliable when:

* A download server stops responding.
* Your connection is interrupted.
* A download becomes stuck.

---

## 🔒 Improved Safety

V2.3.0 includes several additional safety improvements.

Auto Downloader now has stronger protection against downloads trying to save files in places they should not be able to access.

Custom downloads, snapshots, Inbox actions, and normal downloads are all checked more carefully before files are changed.

---

## ✨ V2.3.0 Highlights

The biggest changes in this update are:

* 🔄 **Modrinth Update Checker**
* 📥 **Compatibility Inbox**
* 📸 **Configuration Snapshots**
* ⏯️ **Pause / Resume / Remove Downloads**
* 📁 **Custom Download Folders**
* 🔐 **SHA-512 Support**
* 🦠 **Improved VirusTotal Protection**
* ⏱️ **Better protection against stuck downloads**
* 🔒 **Additional download safety improvements**

---

## 📦 Version

**V2.2.0 → V2.3.0**

V2.3.0 focuses on giving players more control over their downloads while making it easier to keep mods updated, detect potentially incompatible files, save configurations, and recover from download problems.


---
> # Auto Downloader Release V2.2.0 Update Log

### 🔐 Download Security Improvements

* Added mandatory **SHA-256 checksum verification** for configured downloads.
* Added a new `sha256` field to download entries.
* Downloads now require a valid **64-character SHA-256 checksum** before they can start.
* Downloaded files are verified against their configured checksum before being installed.
* Files with an incorrect checksum are rejected instead of being placed into the target folder.
* Downloads are now restricted to **HTTPS URLs**.
* Added protection to prevent redirects from downgrading an HTTPS download to an insecure connection.
* Added a **512 MiB maximum download size** to prevent unexpectedly large downloads.
* Downloads are written to a temporary file and only moved into their final location after verification succeeds.

### ⚠️ Configuration Changes

* Added the new required `sha256` property to download entries.
* Updated generated configuration documentation and examples to include SHA-256 checksums.
* Manual update links now use the configured SHA-256 checksum to verify the downloaded file.
* Removed the automatically generated example download entries from new default configurations.

> **Important:** Configurations created with V2.1.0 or earlier may not contain a `sha256` field. A valid SHA-256 checksum must now be added to each downloadable entry.

Example:

```json
{
  "name": "My Mod",
  "link": "https://example.com/file.jar",
  "type": "mod",
  "fileName": "",
  "sha256": "put_the_64_character_sha256_checksum_here",
  "manual-update": false,
  "manual-link": ""
}
```

### 🌐 Online Configuration Security

* Online configuration URLs are now restricted to **HTTPS**.
* Added validation to ensure online configuration redirects remain on HTTPS.
* Added a **1 MiB size limit** for remote configuration files.
* Added bounded network reads to prevent oversized remote responses from being loaded into memory.
* Online download entries are now accepted only when they contain:

  * A valid HTTPS download URL.
  * A valid SHA-256 checksum.
* Invalid or insecure entries from an online configuration are automatically ignored.
* Manual update settings received from online configurations are cleared before the entry is used.
* Improved failure handling so unsuccessful online configuration requests can safely fall back to the local configuration.

### 🛡️ Online Configuration Permission Improvements

* Reworked the online configuration warning flow.
* When `onlineListPermission` is set to `warning`, the remote download list is no longer fetched before the user gives permission.
* The local configuration is prepared first while waiting for the user's decision.
* The online configuration is fetched only after the user accepts the warning.
* Added protection against starting the same online configuration fetch multiple times.
* If an approved online configuration fails to load, Auto Downloader automatically falls back to the local download list.

### 🦠 VirusTotal Improvements

* Significantly reworked the VirusTotal scanning system.
* VirusTotal scans now return structured results containing:

  * Malicious engine count.
  * Suspicious engine count.
  * Scan outcome.
  * Whether the file should be quarantined.
* Existing VirusTotal reports are now checked using the file's SHA-256 hash before uploading the file.
* Files without an existing report can be uploaded and their analysis result automatically polled.
* Added detection for both **malicious** and **suspicious** VirusTotal results.
* Added request and response limits to improve reliability when communicating with VirusTotal.
* VirusTotal responses are limited to **1 MiB**.
* Added network request timeouts and additional HTTPS redirect validation.
* Files larger than **32 MiB** are now skipped instead of being uploaded for scanning.

### 🚨 Automatic Quarantine

* Added automatic quarantine handling for files flagged by VirusTotal.
* Files reported as malicious or suspicious are automatically moved out of their normal game folder.
* Quarantined files are stored inside:

```text
autodownload-quarantine/
```

* Added automatic filename handling to prevent an existing quarantined file from being overwritten.
* Added improved logging for quarantine success and failure states.

### ⬇️ Download System Improvements

* Added streaming SHA-256 calculation while files are downloading.
* Added checksum validation before replacing existing files.
* Added protection against oversized downloads even when the server does not provide a reliable `Content-Length`.
* Added stricter URL validation for download requests.
* Improved handling of HTTP errors and unsafe redirects.
* Added connection and request timeouts to reduce the chance of downloads hanging indefinitely.
* Improved cleanup behavior when a download fails before verification completes.

### 🛠️ Internal Changes

* Refactored launch-resolution handling for online and local configurations.
* Separated online configuration loading from the initial local launch preparation.
* Added new `ScanResult`, `ScanVerdict`, and `TextResponse` structures to the VirusTotal scanner.
* Reworked VirusTotal scanning from a fire-and-forget process into an asynchronous result-based system.
* Improved remote response size handling to reduce memory and network risks.
* Added additional validation throughout the configuration and download pipeline.
* Improved fallback behavior when remote configuration loading fails.
* General security, networking, and backend reliability improvements.

### 📦 Version Changes

* Updated mod version metadata from `v2.1.0` → `v2.2.0`.

### 📌 Summary

Version 2.2.0 is primarily a **security-focused update** that adds mandatory SHA-256 verification, HTTPS-only downloads, hardened online configuration loading, and a significantly improved VirusTotal scanning system.

Downloads are now verified before installation, remote configurations are not fetched before user approval when permission warnings are enabled, and files detected as malicious or suspicious by VirusTotal can automatically be moved into quarantine.

**Existing V2.1.0 configurations must be updated with valid SHA-256 checksums for downloadable files.**

---
># Auto Downloader Release V2.1.0 Update Log

### 🐛 Bug Fix

* Fixed an issue where pressing F11 (fullscreen toggle) during an active download could cause the download screen to enter an invalid state.
* Added protection to prevent the same mod from being queued or downloaded multiple times while a previous download is still running.
* Improved download state tracking to ensure downloads remain synchronized after UI refreshes or screen recreation.

### 📦 Version Changes

* Updated mod version metadata from `v2.0.0` → `v2.1.0`.

### 📌 Summary

Fixed a bug where pressing F11 during an active download could cause the download screen to glitch, allowing the same mod to be downloaded multiple times. Added improved download state tracking and duplicate-download prevention to ensure downloads remain properly synchronized even after UI refreshes or fullscreen changes.

---
># Auto Downloader Release V2.0.0 Update Log

### 🖥️ UI & UX Improvements

* Added a new `OnlineConfigWarningScreen` to alert users before loading unverified remote configurations.
* Updated the Settings screen with new event handlers and listeners to support remote synchronization options.
* Improved warning prompt behaviors for safer user navigation.

### 🌐 Online Configuration Features

* Added `OnlineConfigLoader` to dynamically fetch and sync download lists from remote URLs.
* Introduced `OnlineConfigMode` to manage different interaction levels with external configurations.
* Implemented `OnlineListPermission` to give users complete control over what remote lists are allowed to do.
* Added `OnlineConfigLoader$OnlineFileList` data structure to securely parse external file metadata.

### ⚙️ Game Launch Improvements

* Added `AutoDownloadClientMod$LaunchResolution` to handle state resolution and download sequencing during game startup.
* Improved launch synchronization to ensure all configurations are finalized before execution.

### 🛠️ Internal Changes

* Refactored backend configuration architecture to natively support both local and remote data structures.
* Integrated URL validation and permission checks into the download loader pipeline.
* General backend cleanup and optimization for smoother external network requests.

### 📦 Version Changes

* Updated mod version metadata from `v1.1.1` → `v2.0.0`.

### 📌 Summary

Version 2.0.0 is a major architecture update that introduces an Online Configuration system, allowing remote configuration fetching, enhanced launch resolution handling, and strict security warning screens for untrusted sources.

---
># Auto Downloader Release V1.1.1 Update Log

This update mainly improves the Settings screen layout and usability, especially for smaller screens and longer menus.

## 🖥 UI & UX Improvements
- Improved overall Settings screen layout
- Added proper scrolling support in the Settings menu
- Added a visible scrollbar for easier navigation
- Improved positioning of buttons and text fields
- Better handling for smaller window sizes
- Improved visibility behavior for UI elements
- Settings menu now updates positions more reliably while scrolling

## ⚙️ Settings Screen Improvements
- Improved layout calculation system
- Better spacing and organization between settings rows
- Improved handling for VirusTotal settings section
- Improved handling for warning toggle section
- Better text field positioning and interaction

## 🛠 Internal Changes
- Refactored Settings screen rendering logic
- Added improved scroll clamping and bounds handling
- Improved internal widget visibility checks
- Cleaner UI positioning system
- General backend cleanup and optimization

## 📦 Version Changes
- Updated mod version metadata from `v1.1.0` → `v1.1.1`

## 📌 Summary
Version 1.1.1 is a smaller refinement update focused on improving the Settings screen experience, making navigation smoother and more reliable.

---
># Auto Downloader Release V1.1.0 Update Log

## 🛡 Download Safety Improvements
- Added a new **Untrusted Download Warning** system
- The app now warns users before downloading from unknown or untrusted websites
- Trusted sources now include:
  - Modrinth
  - CurseForge
  - ForgeCDN
- Added confirmation prompts before continuing risky downloads
- Improved handling for suspicious or unsupported download links

## ⚙️ Settings & Config
- Added a new setting:
  - **Warn On Untrusted Downloads**
- Users can now choose between:
  - `WARN`
  - `IGNORE`
- Improved config save/load handling for new security settings
- Added support for storing trusted download preferences

## 🖥 UI & UX
- Added a brand new **Untrusted Download Warning Screen**
- Improved warning dialog layout and readability
- Better flow between download prompts and confirmation screens
- Improved handling for “Download All” operations when warnings appear
- Cleaner interaction flow before downloads begin

## ⬇️ Download System
- Download system now validates sources before starting downloads
- Improved handling for batch downloads from mixed sources
- Better protection against accidental downloads from unknown domains
- Improved reliability when using “Download All + Restart”

## 🛠 Internal Changes
- Refactored download verification logic
- Improved trusted-domain checking system
- Cleaner integration between prompt screens and download manager
- General backend cleanup and optimization
- Updated internal version metadata to v1.1.0

## 📦 Summary
Version 1.1.0 mainly improves the application's security and user safety by introducing a trusted-source warning system while also refining the overall download workflow.

---
> # Auto Downloader Release V1.0.0 Update Log

This release marks the transition from early development builds into the first stable major release of the application.

# ✨ Major Improvements
- Improved overall application stability
- Reworked internal download handling system
- Improved UI responsiveness and consistency
- Better state management across downloads and restarts
- Cleaner and more organized settings structure
- Improved handling for edge cases and failed operations

# ⬇️ Download System
- Added configurable parallel downloads
- Added support for active download tracking
- Improved failed download recovery handling
- Improved handling for already downloaded files
- Download queue now behaves more reliably
- Better async download processing
- Improved download progress updates

# ⚙️ Config System
- Added support for configurable maximum parallel downloads
- Improved config parsing and validation
- Better handling for invalid config entries
- Cleaner default config structure
- Added clearer explanations and comments in config
- Improved config save/load reliability

# 🖥 UI & UX
- Added controls for adjusting max parallel downloads
- Added increase/decrease settings buttons
- Improved button update behavior
- Better handling for download states
- Improved settings menu descriptions
- Improved download list organization
- Cleaner visual layout and interactions

# 🔄 Restart Features
- Added improved “Download All + Restart” flow
- Added more reliable manual restart handling
- Restart behavior is now more consistent after downloads complete

# 🛡 Security
- Upgraded virus scanning system
- Improved VirusTotal integration
- Better scan configuration handling
- Improved file verification workflow

# 🛠 Internal Changes
- Refactored download manager structure
- Improved internal synchronization handling
- Better file tracking logic
- Cleaner backend architecture
- Improved async task management
- General performance optimizations
- Large-scale internal code cleanup

# 📦 Version Milestone
- Transitioned from beta-style development builds to the first stable `v1.0.0` release
- Improved reliability and maintainability across the entire project
---
> # Auto Downloader Pre-Release V0.3.0 Update Log
### ✨ Improvements
- Added support for comments in the config file (`//` and `#`)
- Config file now includes a clearer header with usage notes
- Improved overall stability and internal state handling

### ⬇️ Download System
- “Download All” now tracks progress better
- Improved handling for failed downloads
- Improved handling for already-downloaded files
- Download buttons now update more reliably during download states

### 🔄 Restart Features
- Added “Download All + Restart” button
- Added a manual “Restart” button after downloads finish
- Restart behavior is now handled more consistently

### 🛠 Internal
- Better config parsing and comment stripping
- Improved download tracking
- Improved button state updates
---
> # Auto Downloader Pre-Release V0.2.0 Update Log
### ✨ Improvements
- Added support for comments in the config file (// and # now work)
- Config file now includes a clearer header with guidance

### ⬇️ Download System
- “Download All” now properly tracks progress
- Improved handling of failed or already-downloaded files

### 🔄 Restart Features
- Added “Download All + Restart” button
- Added manual “Restart” option after downloads complete

### 🧠 Behavior Changes
-Buttons now enable/disable correctly based on download status
-Better detection of active and pending downloads

### 🛠 Internal
- Improved stability and state tracking during downloads
---
Generated by AI