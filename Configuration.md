# Configuration

This page explains how to configure **Auto Downloader V2.3.0**.

> **Important for V2.3.0:**  
> Every downloadable file must use a direct **HTTPS** link and include a valid **SHA-256 or SHA-512 checksum**.

---

## 📁 Config File Location

The configuration file is created automatically when Auto Downloader is launched for the first time.

```text
<your minecraft directory>/config/autodownload/downloads.json
```

For example:

```text
.minecraft/config/autodownload/downloads.json
```

You can edit this file with any normal text editor.

---

# ⚙️ Basic Configuration

A normal configuration looks like this:

```json
{
  "showPromptOnFirstLaunch": true,
  "promptShown": false,
  "enableVirusTotalScan": false,
  "virusTotalApiKey": "",
  "maxConcurrentDownloads": 2,
  "warnOnUntrustedDownloads": true,
  "onlineMode": "false",
  "onlineLink": "",
  "onlineListPermission": "warning",
  "files": [
    {
      "name": "Example Mod",
      "link": "https://example.com/example-mod.jar",
      "type": "mod",
      "fileName": "",
      "sha256": "PUT_SHA256_HERE"
    }
  ]
}
```

---

# 🌍 Global Settings

These settings affect Auto Downloader itself rather than one individual file.

| Setting | Default | Description |
| --- | --- | --- |
| `showPromptOnFirstLaunch` | `true` | Reserved setting. Normally leave this as `true`. |
| `promptShown` | `false` | Managed automatically by Auto Downloader. Do not edit this manually. |
| `enableVirusTotalScan` | `false` | Enables VirusTotal protection. |
| `virusTotalApiKey` | `""` | Your VirusTotal API key. Only needed when VirusTotal scanning is enabled. |
| `maxConcurrentDownloads` | `2` | Maximum number of files Auto Downloader downloads at the same time. |
| `warnOnUntrustedDownloads` | `true` | Shows a warning before downloading files from sources outside trusted platforms such as Modrinth or CurseForge. |
| `onlineMode` | `"false"` | Controls whether Auto Downloader uses a remote online file list. |
| `onlineLink` | `""` | HTTPS link to the online JSON file list. |
| `onlineListPermission` | `"warning"` | Controls whether Auto Downloader asks before using an online file list. |
| `files` | `[]` | Your local list of files Auto Downloader manages. |

---

# ⚡ Maximum Parallel Downloads

`maxConcurrentDownloads` controls how many downloads can run at the same time.

Example:

```json
"maxConcurrentDownloads": 4
```

Supported range:

```text
1 - 10
```

The default is:

```json
"maxConcurrentDownloads": 2
```

A higher number may make multiple downloads finish faster, but it also uses more internet bandwidth.

---

# 🦠 VirusTotal Protection

VirusTotal scanning can be enabled with:

```json
"enableVirusTotalScan": true
```

Then add your VirusTotal API key:

```json
"virusTotalApiKey": "YOUR_API_KEY"
```

Example:

```json
{
  "enableVirusTotalScan": true,
  "virusTotalApiKey": "YOUR_API_KEY"
}
```

When enabled, Auto Downloader scans files before installing them.

If VirusTotal cannot return an acceptable completed result, the file will not be installed.

If you do not want VirusTotal scanning:

```json
"enableVirusTotalScan": false,
"virusTotalApiKey": ""
```

---

# ⚠️ Untrusted Download Warning

By default:

```json
"warnOnUntrustedDownloads": true
```

Auto Downloader can warn you before downloading from sources outside recognised trusted platforms.

To disable the warning:

```json
"warnOnUntrustedDownloads": false
```

Disabling the warning does **not** disable checksum verification.

---

# 📦 File Entries

Every file goes inside the `files` list.

Example:

```json
{
  "name": "My Mod",
  "link": "https://example.com/my-mod.jar",
  "type": "mod",
  "fileName": "",
  "sha256": "PUT_SHA256_HERE"
}
```

---

## File Entry Fields

| Field | Required? | Description |
| --- | --- | --- |
| `name` | Recommended | Name displayed by Auto Downloader. |
| `link` | ✅ Yes | Direct HTTPS download URL. |
| `type` | Recommended | Where the file should be installed. |
| `fileName` | Optional | Exact filename Auto Downloader should use. |
| `sha256` | ✅* | SHA-256 checksum of the exact file. |
| `sha512` | ✅* | SHA-512 checksum of the exact file. |
| `customPath` | Custom only | Folder used when `type` is `custom`. |
| `manual-update` | Optional | Performs a one-time manual update. |
| `manual-link` | Manual update only | Temporary download link used for the manual update. |

> *You need either a valid `sha256` **or** `sha512`. You do not need both.*

---

# 📂 Download Types

Auto Downloader supports five main file types.

| Type | Installed To |
| --- | --- |
| `mod` | `mods/` |
| `resource_pack` | `resourcepacks/` |
| `shader_pack` | `shaderpacks/` |
| `saves` | `saves/` |
| `custom` | Folder specified by `customPath` |

Example:

```json
"type": "mod"
```

For best compatibility, use the values shown above.

If Auto Downloader does not recognise a type, it falls back to:

```text
mod
```

---

# 🔐 SHA-256 & SHA-512 Checksums

V2.3.0 requires every download to have a valid checksum.

This protects you from downloading a file that is different from the one expected by the configuration.

You can use either SHA-256 or SHA-512.

## SHA-256

```json
"sha256": "64_CHARACTER_SHA256_HASH"
```

A SHA-256 checksum contains **64 hexadecimal characters**.

Example:

```json
{
  "name": "Example Mod",
  "link": "https://example.com/example.jar",
  "type": "mod",
  "fileName": "",
  "sha256": "YOUR_64_CHARACTER_SHA256_HASH"
}
```

---

## SHA-512

V2.3.0 also supports SHA-512.

```json
"sha512": "128_CHARACTER_SHA512_HASH"
```

A SHA-512 checksum contains **128 hexadecimal characters**.

Example:

```json
{
  "name": "Example Mod",
  "link": "https://example.com/example.jar",
  "type": "mod",
  "fileName": "",
  "sha512": "YOUR_128_CHARACTER_SHA512_HASH"
}
```

You normally only need **one checksum type**.

> If both a valid SHA-256 and SHA-512 are provided, Auto Downloader uses SHA-512 for verification.

---

# 📝 How `fileName` Works

`fileName` controls the filename Auto Downloader looks for and saves.

Example:

```json
"fileName": "sodium-fabric.jar"
```

Auto Downloader determines the filename using this order:

1. If `fileName` is provided, Auto Downloader uses it.
2. If `fileName` is blank, Auto Downloader tries to get the filename from the download URL.
3. If the URL does not provide a usable filename, Auto Downloader creates one using the entry's `name`.

Example:

```json
{
  "name": "Example Mod",
  "link": "https://example.com/files/example-mod-1.0.jar",
  "type": "mod",
  "fileName": "",
  "sha256": "YOUR_SHA256"
}
```

Auto Downloader can detect:

```text
example-mod-1.0.jar
```

from the URL.

---

# 💾 Automatic `fileName` Saving

If you leave:

```json
"fileName": ""
```

Auto Downloader can automatically save the actual downloaded filename back into `downloads.json` after a successful download.

For example:

Before:

```json
"fileName": ""
```

After downloading:

```json
"fileName": "example-mod-1.0.jar"
```

This is normal.

Do not be surprised if Auto Downloader changes parts of `downloads.json` automatically.

---

# 📁 Custom Download Folders

V2.3.0 adds:

```json
"type": "custom"
```

This allows a configuration to place a file into another folder inside your Minecraft directory.

Example:

```json
{
  "name": "Custom Library File",
  "link": "https://example.com/file.dat",
  "type": "custom",
  "customPath": "libraries/my-pack",
  "fileName": "file.dat",
  "sha256": "YOUR_SHA256"
}
```

This would install the file inside:

```text
.minecraft/libraries/my-pack/
```

---

## Custom Path Rules

`customPath` must be a folder **inside your Minecraft directory**.

✅ Valid:

```json
"customPath": "libraries/my-pack"
```

```json
"customPath": "custom/content"
```

❌ Do not use an absolute path:

```json
"customPath": "C:/Users/User/Desktop"
```

❌ Do not try to leave the Minecraft directory:

```json
"customPath": "../../Desktop"
```

Auto Downloader blocks unsafe custom paths.

---

# 🌐 Online Configuration

Auto Downloader can load its download list from an online JSON file.

This is useful for modpacks, servers, groups, or anyone who wants to manage one file list for multiple users.

The main settings are:

```json
"onlineMode": "false",
"onlineLink": "",
"onlineListPermission": "warning"
```

---

## `onlineMode`

There are four modes.

### `false`

```json
"onlineMode": "false"
```

Only use the local `files` list inside `downloads.json`.

This is the default.

---

### `true`

```json
"onlineMode": "true"
```

Use only the files from `onlineLink`.

The local `files` list is not used for the active download list.

---

### `both`

```json
"onlineMode": "both"
```

Use:

- Files from the online list.
- Files from the local `files` list.

---

### `p-true`

```json
"onlineMode": "p-true"
```

Prefer the online list.

Auto Downloader tries `onlineLink` first.

If the online list cannot be loaded or does not contain a usable list, Auto Downloader falls back to your local `files`.

This is useful if you want online updates but still want an offline backup configuration.

---

# 🔗 `onlineLink`

Example:

```json
"onlineLink": "https://example.com/downloads.json"
```

The URL must use:

```text
https://
```

The remote JSON should contain a `files` list.

Example online configuration:

```json
{
  "files": [
    {
      "name": "Example Mod",
      "link": "https://example.com/example-mod.jar",
      "type": "mod",
      "fileName": "",
      "sha256": "YOUR_SHA256"
    },
    {
      "name": "Example Resource Pack",
      "link": "https://example.com/example-pack.zip",
      "type": "resource_pack",
      "fileName": "",
      "sha512": "YOUR_SHA512"
    }
  ]
}
```

Online entries must have:

- A valid HTTPS download URL.
- A valid SHA-256 or SHA-512 checksum.

Invalid or unsafe online entries are ignored.

---

# 🛡️ Online List Permission

`onlineListPermission` controls whether Auto Downloader is allowed to use an online download list.

## Ask First

Default:

```json
"onlineListPermission": "warning"
```

Auto Downloader asks before using the online list.

This is recommended for most users.

---

## Always Allow

```json
"onlineListPermission": "true"
```

Use the online download list without asking every time.

---

## Disable Online Lists

```json
"onlineListPermission": "false"
```

Ignore the online download list.

Your local configuration will be used instead.

---

# 🔄 Manual Update

Local file entries can use a one-time manual update.

This is useful when you want to replace the download URL for one file manually.

Example:

```json
{
  "name": "Example Mod",
  "link": "https://example.com/example-old.jar",
  "type": "mod",
  "fileName": "example-old.jar",
  "sha256": "SHA256_OF_THE_NEW_FILE",
  "manual-update": true,
  "manual-link": "https://example.com/example-new.jar"
}
```

When Auto Downloader starts, it attempts to download the file from:

```json
"manual-link"
```

The downloaded file must still match the checksum configured for the entry.

After a successful manual update, Auto Downloader automatically:

- Changes `link` to the new link.
- Updates the saved filename.
- Sets `manual-update` back to `false`.
- Clears `manual-link`.

So this:

```json
"manual-update": true,
"manual-link": "https://example.com/example-new.jar"
```

will automatically return to:

```json
"manual-update": false,
"manual-link": ""
```

after the update succeeds.

> Manual updates are intended for entries stored in your local configuration. Online file lists cannot force manual updates.

---

# 💬 Comments in the Config

Auto Downloader allows full-line comments beginning with:

```text
//
```

or:

```text
#
```

Example:

```json
{
  "files": [

    // Performance Mods
    {
      "name": "Sodium",
      "link": "https://example.com/sodium.jar",
      "type": "mod",
      "fileName": "",
      "sha256": "YOUR_SHA256"
    }

  ]
}
```

You can also use:

```text
# Resource Packs
```

Comments must be on their own line.

---

# 📋 Full V2.3.0 Example

```json
{
  "showPromptOnFirstLaunch": true,
  "promptShown": false,

  "enableVirusTotalScan": false,
  "virusTotalApiKey": "",

  "maxConcurrentDownloads": 2,
  "warnOnUntrustedDownloads": true,

  "onlineMode": "false",
  "onlineLink": "",
  "onlineListPermission": "warning",

  "files": [

    // --- Mods ---
    {
      "name": "Sodium",
      "link": "https://example.com/mods/sodium.jar",
      "type": "mod",
      "fileName": "",
      "sha256": "YOUR_64_CHARACTER_SHA256"
    },

    // --- Resource Packs ---
    {
      "name": "My Texture Pack",
      "link": "https://example.com/resourcepacks/texture-pack.zip",
      "type": "resource_pack",
      "fileName": "",
      "sha512": "YOUR_128_CHARACTER_SHA512"
    },

    // --- Shader Packs ---
    {
      "name": "Complementary Shaders",
      "link": "https://example.com/shaders/complementary.zip",
      "type": "shader_pack",
      "fileName": "",
      "sha256": "YOUR_64_CHARACTER_SHA256"
    },

    // --- World Saves ---
    {
      "name": "Starter World",
      "link": "https://example.com/worlds/starter.zip",
      "type": "saves",
      "fileName": "starter.zip",
      "sha256": "YOUR_64_CHARACTER_SHA256"
    },

    // --- Custom File ---
    {
      "name": "Custom Library File",
      "link": "https://example.com/files/library.dat",
      "type": "custom",
      "customPath": "libraries/my-pack",
      "fileName": "library.dat",
      "sha256": "YOUR_64_CHARACTER_SHA256"
    }

  ]
}
```

---

# ❗ Common Problems

## File keeps appearing as missing

Make sure `fileName` exactly matches the file stored on your computer.

For example:

```json
"fileName": "example-mod-1.2.3.jar"
```

The extension matters.

---

## Download does not start

Check that:

- `link` is not blank.
- The URL begins with `https://`.
- You added a valid SHA-256 or SHA-512 checksum.
- The checksum belongs to the exact file linked by `link`.

---

## Checksum Error

If Auto Downloader says the checksum does not match, the downloaded file is different from the file your configuration expects.

Do **not** simply remove checksum protection.

Instead, verify that:

- You copied the correct download URL.
- You copied the checksum for that exact file/version.
- The file has not changed since the checksum was created.

---

## File downloads to the wrong folder

Check:

```json
"type"
```

Recommended values are:

```text
mod
resource_pack
shader_pack
saves
custom
```

Unknown values fall back to `mod`.

---

## Custom file does not download

Make sure you have:

```json
"type": "custom"
```

and:

```json
"customPath": "your/folder"
```

The path must stay inside your Minecraft directory.

---

## Online list is not being used

Check all three settings:

```json
"onlineMode": "true",
"onlineLink": "https://example.com/downloads.json",
"onlineListPermission": "warning"
```

Also make sure:

- `onlineLink` uses HTTPS.
- The online JSON is valid.
- The online JSON contains a `files` array.
- Every online file has a valid checksum.

---

# ✅ Recommended Setup

For most normal users:

```json
{
  "enableVirusTotalScan": false,
  "maxConcurrentDownloads": 2,
  "warnOnUntrustedDownloads": true,
  "onlineMode": "false",
  "onlineLink": "",
  "onlineListPermission": "warning"
}
```

Then add your downloads inside:

```json
"files": []
```

For every file, remember the three most important things:

```text
HTTPS download link
Correct file type
SHA-256 or SHA-512 checksum
```

That is enough for a normal Auto Downloader setup.