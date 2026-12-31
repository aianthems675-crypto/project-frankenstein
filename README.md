# Project Frankenstein for XenoAtlas

[**Windows Manager 3.1.2 + Gameplay 1.1.1**](https://github.com/NarsheArchives/project-frankenstein/releases/tag/v3.1.2) · [**Mac 3.0 dialogue preview**](https://github.com/NarsheArchives/project-frankenstein/releases/tag/v3.0) · [Older Windows installers](https://github.com/NarsheArchives/project-frankenstein/releases/tag/windows-2.2-mac-3.0)

Windows Manager 3.1.2 recognizes **both fresh and updated Windows x64 copies of XenoAtlas 1.1.3** (build `46900a0a5`). If your fresh download has eight `base_` files in the packs folder, leave them as they are. If you updated Atlas, keep its matching update pack in place.

## Gear battle fix in Gameplay 1.1.1

When the battle HUD replaces the original commands and results, Fast (FXAA) and Fine (SMAA) now skip hidden menu elements. This fixes the slowdown we reproduced when the Gear command wheel appeared. You can keep your anti-aliasing setting.

**Already using Manager 3.1.2?** Download only [**Frankenstein-Gameplay-1.1.1.zip**](https://github.com/NarsheArchives/project-frankenstein/releases/download/v3.1.2/Frankenstein-Gameplay-1.1.1.zip). Leave it zipped. Close Atlas and open the installed manager. Select **Install gameplay ZIP**, choose the file and check for **1.1.1**. Select **Check game files**, then **Play**. You can update directly from 1.0.0 or 1.1.0. To undo an update, close Atlas and select **Roll back**.

## New Windows installation

Under **Assets**, choose Manager 3.1.2 and Gameplay 1.1.1. Skip the older 1.1.0 ZIP. Extract **Frankenstein-Windows-Manager-3.1.2.zip** and keep **Frankenstein-Gameplay-1.1.1.zip** zipped. The automatic source archives are for developers.

1. Make a manual save, back up your data and close Atlas. Open **Frankenstein Manager.exe** in the extracted folder.
2. Select the folder containing **XenoAtlas.exe** and choose your features. Use a new local destination such as `C:\Games\Frankenstein312`, outside Atlas, OneDrive and any existing Frankenstein installation.
3. Choose **Install**. If you used **Install & play**, close the game after setup. Open the manager **inside the new installation**.
4. Choose **Install gameplay ZIP** and select **Frankenstein-Gameplay-1.1.1.zip**. When it shows **1.1.1**, choose **Check game files**, then **Play**.

**Coming from 3.0?** Keep your old folder until you confirm your progress. Only transfer matching manual memory cards through setup when offered. Autosaves and battle retries stay with the old version.

**Visual only** keeps the US script and original progression. **Dialogue only** adds conversation windows and history. For just the battle interface, select **Custom** and enable only **Battle HUD and results**. These visual options can reuse a verified US import (5 GB free) or both original US BIN discs (7 GB). **Complete** adds the revised script, fixes and balance changes. It needs both original US BIN files, the conversion package and 10 GB free.

## Also included from Gameplay 1.1.0

- New emblems across menus, shops and battle commands, plus a clearer party switch screen.
- Speaker tabs stay with the current line while you wait to advance dialogue.
- Refined battle HP timing, five-digit Gear HP, Booster labels and reward totals for multi-digit gains and temporary HP bonuses.
- The party Gear page shows the boarding controls. With Party and Journal enabled, press **L2 + R2** (LT + RT) together on the world map where boarding is allowed. From Party, **L2** opens the Journal and **R2** opens the Bestiary.

The manager includes gameplay 1.0.0. Install the separate 1.1.1 ZIP for these changes. Your feature selections carry over.

## Mac 3.0 dialogue preview

Download **Frankenstein-Mac-Manager-3.0-Dialogue-Preview.zip** from [the 3.0 release](https://github.com/NarsheArchives/project-frankenstein/releases/tag/v3.0). This separate Apple Silicon preview supports Atlas 1.1.1 through 1.1.3. Run Atlas with your own US discs first and quit. Extract the ZIP, open **Frankenstein.app**, confirm your Atlas app, pick a mode and click **Open**. The unsigned preview includes dialogue, opacity and history with the original US script. Intel gameplay is unsupported.

## File verification

The Windows manager is unsigned. Keep your system protections enabled. The installed manager verifies the gameplay package signature before applying it.

| Download | SHA-256 |
| --- | --- |
| Manager 3.1.2 ZIP | `24e8edc8c99facbacedc5b806eec3375f37c1e811404aa54b3489d809816b5c3` |
| Gameplay 1.1.1 ZIP | `adb97863a7a797cdf8ee5586943d84635b8e7e9452ff75abdd976f4fa1e8b90e` |
| Previous Gameplay 1.1.0 ZIP | `aed00603dcad140dbdd24acae55aa9bf8358f15aa1fab31628c0b9795e22ec0f` |

## Previous versions

[Windows Manager 3.0 and the 3.0 guide](https://github.com/NarsheArchives/project-frankenstein/releases/tag/v3.0) remain available. [Windows 2.2 for Atlas 1.1.3 and 2.1 for Atlas 1.1.1](https://github.com/NarsheArchives/project-frankenstein/releases/tag/windows-2.2-mac-3.0) use **Install.cmd**.

Independent fan project by Narshe Archives. Thanks to the XenoAtlas team. No game files or saves are included.
