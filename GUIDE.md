# Project Frankenstein · Classic HD

**Windows Manager 3.2.0 for XenoAtlas 1.1.4 x64**  
Build `a1181d6bb` · Community playtest

Classic HD brings the look of the original game to sharper menus, dialogue, battle commands and results. Install the parts you want. Visual only keeps the US script and normal combat rules. The texture mix and voice demo are separate options.

[Download Windows Manager 3.2.0](https://github.com/NarsheArchives/project-frankenstein/releases/download/v3.2.0/Frankenstein-Windows-Manager-3.2.0.zip) · [Release page](https://github.com/NarsheArchives/project-frankenstein/releases/tag/v3.2.0) · [XenoAtlas Discord](https://discord.gg/FR8VaptSW)

## Start here

1. Check `build_id.txt` next to `XenoAtlas.exe`. This release supports the Windows 1.1.4 full installation and supported copies updated through Atlas. Keep the Atlas packs together.
2. Make a manual save, close Atlas and extract the Windows manager ZIP. Open **Frankenstein Manager.exe**. The Windows application is unsigned. Use a copy from the project release and check the published SHA-256.
3. Start with **Visual only** or choose **Dialogue only** for conversation windows and history. Choose **Custom** for individual switches. Choose **Complete** for both English script profiles, gameplay repairs and balance changes.
4. Select the Atlas folder, then choose a **new, local game folder**. Keep your previous installation. Select **Install & play**. The manager runs file and engine checks during setup.
5. Next time, open the installed manager or its shortcut. **Play** opens the campaign. **Features & opacity** changes installed options. Make a manual save before switching script profiles. Each script uses its own memory cards.

### What you need

| Setup | Inputs | Free space |
| --- | --- | --- |
| Visual or Dialogue | Compatible Atlas import of both US discs | 5 GB |
| Visual or Dialogue without a compatible import | Both original US BIN files | 7 GB |
| Complete | Both original US BIN files and the verified conversion archive | 10 GB |
| Optional voice demo | Demo ZIP and both original US BIN files | 6 GiB extra |
| Optional textures | The prepared SBX folder, Verm 2.1 ZIP and Atlas imports | Allow space for both sources and the Atlas caches |

The manager checks a Python runtime for setup and uses a separate conversion archive for repairs or revised English. It can fetch those dependencies. See **START HERE.txt** for offline setup. Use the original 2,352-byte-per-sector US BIN files. The folder picker searches subfolders.

## Get the optional files

Join the [XenoAtlas Discord](https://discord.gg/FR8VaptSW) first, then open the author threads below. The manager works without these downloads. Each creator controls availability. If a listed version is missing, leave that option off until a compatible copy is available.

### Prepare SBX Classic

**Using Slimebuck’s current download?** [SBX.zip](https://drive.google.com/file/d/1SXBWY3-QxhYN4x1YWuzY6sVlZCr1PCAn/view) was listed as **Beta 5** on January 1, 2027. Follow [Slimebuck’s Atlas instructions](https://discord.com/channels/1548676814489124896/1582905074483462266) for standalone use. Keep it zipped and enable it in **Options → Lang & Mods → Mods**. Leave **Mix textures** off with Beta 5. Check the thread for version changes, as the author may reuse the same link.

**Using the 3.2.0 texture mix?** This preset was tested with **SBX Core Beta 3** and **Verm 2.1**. The older Core link is offline. If you already have a working mix, keep both imports and their sources in place. Otherwise, skip this preset unless you have the original `SBXcore.zip`. Renaming the newer ZIP won’t produce the required import.

1. Start with **Core Beta 3** (`SBXcore.zip`). The separate backgrounds archive is unnecessary.
2. Extract the ZIP. Inside `SBXBETA3\SBXcore`, copy **field**, **sprites** and **battle** to a new empty folder named **SBX Classic**. Keep the original extraction untouched.
3. Omit **battle\gears** from the copy. Keep **battle\effects**, **battle\enemies**, **battle\party** and the PNG directly inside **battle**. Leave **portraits** and **ui** out. This folder should have **1,635 files**.

```text
SBX Classic/
  battle/
    effects/
    enemies/
    party/
    f5f2804f54c6d832.png
  field/
  sprites/
```

### Get Verm 2.1

Go to [Vermili0n’s 2.1 release](https://github.com/Vermili0n/xenogears-hd/releases/tag/2.1) and choose the **whole HD pack** in the release description. The [full XenogearsHD_pack.zip](https://pub-7ca2f046a4e84bbf8186e1c2ee412ace.r2.dev/v2.1/XenogearsHD_pack.zip) is about **18.6 GB**. Leave it zipped. The portable program, frame fix and small update ZIP cannot replace the full pack.

### Mix textures

Open **Play** in the installed manager. Enable **HD textures** and **HD sprites**. In Atlas’s Textures menu, import the prepared **SBX Classic folder** and **XenogearsHD_pack.zip**. Wait for both imports to finish, close Atlas, then choose **Mix textures** in the installed manager. Keep both source paths in place. Atlas may continue reading them during play.

| What you see | Source |
| --- | --- |
| Walking party, villagers and on-foot battle party | SBX Classic |
| Enemies, supported scenery, ground, world textures and battle stages | Verm 2.1 |
| Portraits and Gear models | Original game and Atlas rendering |

**Restore previous** puts back your earlier texture choices and leaves both imports installed. If the preset cannot find a pack, check that you imported one full matching copy of each in the managed game, that the folder has the structure above and that both imports finished. Areas without replacement art use Atlas’s usual fallback. Initial HD preparation can take several minutes on an external drive.

## Optional Echo-S demo

1. Open the [Echo-S XG demo announcement](https://discord.com/channels/1548676814489124896/1582433376650924142/1582559679073226843) in the XenoAtlas Discord. The **Download** link is for Tsunamods’ launcher package. For the Frankenstein importer, look for **Tsunamods-Echo-S-XG.zip** preview **2026.12.15.7**. The [Tsunamods Community](https://discord.com/invite/tsunamods-community-277610501721030656) is another place to check availability. Keep the original ZIP intact. You can skip the separate launcher for this test.
2. Close Atlas. Choose **Install Echo-S** and select the ZIP and the folder containing both original US BIN files. Allow an extra **6 GiB**.
3. Choose **Play Echo-S** and start a new game. The preview uses Tsunamods’ dialogue, names, recordings and page timing with Classic HD dialogue and conversation history. Only the demo’s content is voiced.
4. Choose **Play** to return to the main campaign. The demo uses separate memory cards, autosaves and settings. The campaign’s texture mix, objectives, journal and balance settings stay in the campaign.

A different demo version needs a new compatibility check. If something goes wrong, share your preview version, Atlas build, location and whether you waited or advanced the page in [the mod thread](https://discord.com/channels/1548676814489124896/1586578310404513822). Please avoid spoilers, private paths and save files.

## Updating and recovery

- Moving from 3.1 or earlier requires a fresh setup. Copy only compatible manual cards. Keep the old installation until you have checked the new save in game.
- Classic HD is included. **Gameplay 1.0.0** is the starting version for this manager line. Use only updates made for Manager 3.2 and Atlas 1.1.4. The older 3.1 gameplay ZIPs target a different Atlas build.
- Use **Back up saves** for manual cards and settings. Keep your own independent backup. Use **Recover** if an interrupted gameplay update offers that button.
- For stock play, launch your original Atlas installation.

**Windows ZIP SHA-256**

```text
bcde6925df4b02f99e01f0be211a80d8b523331d4709e99513e23fc79e58de2a
```

Thanks to the XenoAtlas team for the foundation. This is an independent community add-on. Obtain each optional project separately from its creators. Share only the manager ZIP and guide. Installed game folders, texture sources, voices, disc images and saves stay private.
