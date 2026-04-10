<html>
<body>
<h2>Config File Location</h2>
<p>The config file is created automatically on the first launch at:</p>
<pre><code>&lt;your minecraft directory&gt;/config/autodownload/downloads.json
</code></pre>
<hr>
<h2>Top-level Fields</h2>

Field | Type | Description
-- | -- | --
showPromptOnFirstLaunch | boolean | Reserved for future use. Leave as true.
promptShown | boolean | Managed automatically by the mod. Do not edit.
files | array | List of file entries to check on every launch.


<p>The <code>type</code> field is case-insensitive — <code>"Mod"</code>, <code>"mods"</code>, and <code>"MOD"</code> all work the same way. Unrecognised values fall back to <code>mod</code>.</p>
<hr>
<h2>How fileName Works</h2>
<p>When checking for an existing file and when saving a download, the mod resolves the file name using this priority order:</p>
<ol>
<li><strong><code>fileName</code> is set</strong> — uses that value. If it has no extension, the default extension for the type is appended automatically.</li>
<li><strong><code>fileName</code> is blank, URL has a filename</strong> — the name is taken from the end of the download URL (e.g. <code>https://example.com/files/coolmod-1.2.jar</code> → <code>coolmod-1.2.jar</code>).</li>
<li><strong>URL has no usable filename</strong> — falls back to a sanitised version of <code>name</code> plus the default extension.</li>
</ol>
<p>If a file with the resolved name already exists in the target folder, the mod considers that entry satisfied and will <strong>not</strong> prompt for it.</p>
<blockquote>
<p>If two downloads would produce the same file name, the newer one is saved as <code>filename (1).jar</code>, <code>filename (2).jar</code>, and so on.</p>
</blockquote>
<hr>
<h2>Automatic fileName Saving</h2>
<p>When <code>fileName</code> is left blank and a download completes successfully, the mod <strong>writes the saved file name back into <code>downloads.json</code> automatically</strong>. On future launches it uses that stored name to check for the file, making the lookup faster and more reliable.</p>
<p>You will notice your config updating itself after a first-time download — this is expected behaviour.</p>
<hr>
<h2>Comments in the Config</h2>
<p>Lines starting with <code>//</code> or <code>#</code> are stripped before the file is parsed, so you can freely annotate your config:</p>
<pre><code class="language-json">// Core mod required for the pack
{
  "name": "Transit Mod",
  "link": "https://example.com/transit.jar",
  "type": "mod",
  "fileName": ""
}
</code></pre>
<hr>
<h2>Full Example</h2>
<pre><code class="language-json">{
  "showPromptOnFirstLaunch": true,
  "promptShown": false,
  "files": [

    // --- Mods ---
    {
      "name": "Sodium",
      "link": "https://example.com/mods/sodium-fabric-0.5.3.jar",
      "type": "mod",
      "fileName": "sodium-fabric-0.5.3.jar"
    },

    // --- Resource Packs ---
    {
      "name": "My Texture Pack",
      "link": "https://example.com/packs/mytexturepack.zip",
      "type": "resource_pack",
      "fileName": ""
    },

    // --- Shader Packs ---
    {
      "name": "Complementary Shaders",
      "link": "https://example.com/shaders/complementary.zip",
      "type": "shader_pack",
      "fileName": ""
    },

    // --- World Saves ---
    {
      "name": "Starter World",
      "link": "https://example.com/worlds/starter.zip",
      "type": "saves",
      "fileName": "starter.zip"
    }

  ]
}
</code></pre>
<hr>
<h2>Common Mistakes</h2>
<p><strong>File keeps showing as missing even though I downloaded it manually.</strong>
Set <code>fileName</code> to the exact name of the file on disk, including the extension. Without it, the mod may look for a different name than what you have saved.</p>
<p><strong>The mod downloaded the file but used the wrong name.</strong>
Your URL probably doesn't end with a readable filename. Set <code>fileName</code> explicitly to control what it saves as.</p>
<p><strong>I added an entry but nothing happens.</strong>
Make sure <code>link</code> is not blank. Also confirm <code>type</code> is one of the four supported values — an unrecognised value silently falls back to <code>mod</code> and saves to the wrong folder.</p></body></html><!--EndFragment-->
</body>
</html># Configuration

## Config File Location

The config file is created automatically on the first launch at:

```
<your minecraft directory>/config/autodownload/downloads.json
```

---

## Top-level Fields

| Field | Type | Description |
|---|---|---|
| `showPromptOnFirstLaunch` | boolean | Reserved for future use. Leave as `true`. |
| `promptShown` | boolean | Managed automatically by the mod. Do not edit. |
| `files` | array | List of file entries to check on every launch. |

---

## File Entry Fields

Each object inside the `files` array describes one file the mod should check for.

| Field | Required | Description |
|---|---|---|
| `name` | ✅ | Display name shown in the Download Prompt UI. |
| `link` | ✅ | Direct download URL. Must point straight to the file, not a web page. |
| `type` | ✅ | File category. Controls which folder it saves to. See [[Supported Types](https://claude.ai/chat/59f33c3b-7e1f-4cc4-945a-8c59b2ec72c9#supported-types)](#supported-types). |
| `fileName` | ❌ | Exact file name to save on disk. Leave blank to let the mod detect it automatically. |

> Entries with a blank or missing `link` are silently ignored.

---

## Supported Types

| `type` value | Saves to | Default extension |
|---|---|---|
| `mod` | `mods/` | `.jar` |
| `resource_pack` | `resourcepacks/` | `.zip` |
| `shader_pack` | `shaderpacks/` | `.zip` |
| `saves` | `saves/` | `.zip` |

The `type` field is case-insensitive — `"Mod"`, `"mods"`, and `"MOD"` all work the same way. Unrecognised values fall back to `mod`.

---

## How fileName Works

When checking for an existing file and when saving a download, the mod resolves the file name using this priority order:

1. **`fileName` is set** — uses that value. If it has no extension, the default extension for the type is appended automatically.
2. **`fileName` is blank, URL has a filename** — the name is taken from the end of the download URL (e.g. `https://example.com/files/coolmod-1.2.jar` → `coolmod-1.2.jar`).
3. **URL has no usable filename** — falls back to a sanitised version of `name` plus the default extension.

If a file with the resolved name already exists in the target folder, the mod considers that entry satisfied and will **not** prompt for it.

> If two downloads would produce the same file name, the newer one is saved as `filename (1).jar`, `filename (2).jar`, and so on.

---

## Automatic fileName Saving

When `fileName` is left blank and a download completes successfully, the mod **writes the saved file name back into `downloads.json` automatically**. On future launches it uses that stored name to check for the file, making the lookup faster and more reliable.

You will notice your config updating itself after a first-time download — this is expected behaviour.

---

## Comments in the Config

Lines starting with `//` or `#` are stripped before the file is parsed, so you can freely annotate your config:

```json
// Core mod required for the pack
{
  "name": "Transit Mod",
  "link": "https://example.com/transit.jar",
  "type": "mod",
  "fileName": ""
}
```

---

## Full Example

```json
{
  "showPromptOnFirstLaunch": true,
  "promptShown": false,
  "files": [

    // --- Mods ---
    {
      "name": "Sodium",
      "link": "https://example.com/mods/sodium-fabric-0.5.3.jar",
      "type": "mod",
      "fileName": "sodium-fabric-0.5.3.jar"
    },

    // --- Resource Packs ---
    {
      "name": "My Texture Pack",
      "link": "https://example.com/packs/mytexturepack.zip",
      "type": "resource_pack",
      "fileName": ""
    },

    // --- Shader Packs ---
    {
      "name": "Complementary Shaders",
      "link": "https://example.com/shaders/complementary.zip",
      "type": "shader_pack",
      "fileName": ""
    },

    // --- World Saves ---
    {
      "name": "Starter World",
      "link": "https://example.com/worlds/starter.zip",
      "type": "saves",
      "fileName": "starter.zip"
    }

  ]
}
```

---

## Common Mistakes

**File keeps showing as missing even though I downloaded it manually.**
Set `fileName` to the exact name of the file on disk, including the extension. Without it, the mod may look for a different name than what you have saved.

**The mod downloaded the file but used the wrong name.**
Your URL probably doesn't end with a readable filename. Set `fileName` explicitly to control what it saves as.

**I added an entry but nothing happens.**
Make sure `link` is not blank. Also confirm `type` is one of the four supported values — an unrecognised value silently falls back to `mod` and saves to the wrong folder.