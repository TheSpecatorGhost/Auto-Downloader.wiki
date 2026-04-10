<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation</h1>
<hr>
<h2>Requirements</h2>
<ul>
<li>Minecraft <strong>1.20.1</strong></li>
<li><a href="https://fabricmc.net/use/installer/">Fabric Loader</a></li>
<li><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></li>
</ul>
<hr>
<h2>Steps</h2>
<ol>
<li>Install <strong>Fabric Loader</strong> for Minecraft 1.20.1 using the official installer.</li>
<li>Download <strong>Fabric API</strong> and place it in your <code>mods/</code> folder.</li>
<li>Download the latest <code>autodownload-x.x.x.jar</code> and place it in your <code>mods/</code> folder.</li>
<li>Launch the game once — the config file is generated automatically.</li>
<li>Close the game, then edit the config to add your files.</li>
</ol>
<blockquote>
<p>See the <a href="https://claude.ai/chat/Configuration">Configuration</a> page for a full guide on setting up the config.</p>
</blockquote>
<hr>
<h2>Finding Your Minecraft Folder</h2>

Platform | Path
-- | --
Windows | %appdata%\.minecraft
macOS | ~/Library/Application Support/minecraft
Linux | ~/.minecraft


<p>If you are using a custom launcher or profile, the game directory may be different. Check your launcher settings for the correct path.</p>
<hr>
<h2>Verifying It Works</h2>
<p>After setting up your config, relaunch the game. If any files listed in your config are missing, the <strong>Download Prompt</strong> screen will appear automatically once the main menu loads.</p>
<p>If the prompt does not appear, check that:</p>
<ul>
<li>Your <code>downloads.json</code> config exists at <code>config/autodownload/downloads.json</code></li>
<li>At least one entry has a valid <code>link</code> field</li>
<li>The files are not already present in their target folders</li>
</ul>
<hr>
<p>← <a href="https://claude.ai/chat/Home">Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># Installation

← [[Back to Home](https://claude.ai/chat/Home)](Home)

---

## Requirements

- Minecraft **1.20.1**
- [[Fabric Loader](https://fabricmc.net/use/installer/)](https://fabricmc.net/use/installer/)
- [[Fabric API](https://modrinth.com/mod/fabric-api)](https://modrinth.com/mod/fabric-api)

---

## Steps

1. Install **Fabric Loader** for Minecraft 1.20.1 using the official installer.
2. Download **Fabric API** and place it in your `mods/` folder.
3. Download the latest `autodownload-x.x.x.jar` and place it in your `mods/` folder.
4. Launch the game once — the config file is generated automatically.
5. Close the game, then edit the config to add your files.

> See the [[Configuration](https://claude.ai/chat/Configuration)](Configuration) page for a full guide on setting up the config.

---

## Finding Your Minecraft Folder

| Platform | Path |
|---|---|
| Windows | `%appdata%\.minecraft` |
| macOS | `~/Library/Application Support/minecraft` |
| Linux | `~/.minecraft` |

If you are using a custom launcher or profile, the game directory may be different. Check your launcher settings for the correct path.

---

## Verifying It Works

After setting up your config, relaunch the game. If any files listed in your config are missing, the **Download Prompt** screen will appear automatically once the main menu loads.

If the prompt does not appear, check that:
- Your `downloads.json` config exists at `config/autodownload/downloads.json`
- At least one entry has a valid `link` field
- The files are not already present in their target folders

---

← [[Back to Home](https://claude.ai/chat/Home)](Home)