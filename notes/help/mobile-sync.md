---
tags:
  - help
---

# Phone sync: Remotely Save + Dropbox

The PC and the phone both sync the vault to the same Dropbox folder. Git (GitHub) is only used
from the PC, for history. The phone never touches git.

The vault on the PC is `C:\Users\ma759\personal\learning-lab\notes`. Obsidian names a vault after
its folder, so the PC vault is called `notes`. Remotely Save would use that name as the Dropbox
folder, so we set the folder name by hand to `learning-lab` on both devices.

## 1. On the PC (one time, after the move)

1. Obsidian → **Open folder as vault** → pick `C:\Users\ma759\personal\learning-lab\notes`.
2. Settings → **Community plugins** → turn on, and check that **Remotely Save** is enabled.
   Its settings are not in git, so if the plugin is missing, install it from **Browse** and
   **Auth** with Dropbox again.
3. Remotely Save settings → **Advanced** → **Change the remote base directory** → `learning-lab`.
4. Click the sync icon (circle arrows) in the left ribbon. The whole vault uploads to the new
   Dropbox folder.

## 2. On the Android phone

Start a fresh vault, so old files don't upload into the new folder:

1. Obsidian → **Create new vault** → name it `learning-lab` → store in device storage.
2. Settings → **Community plugins** → turn on → install and enable **Remotely Save**.
3. Remotely Save → **Dropbox** → **Auth** with the same Dropbox account.
4. Remote base directory: `learning-lab` (it is the default here, since the vault has that name).
5. Tap sync. Your notes download. Set auto-run to every 5 minutes.
6. When it works, delete the old `learning` vault on the phone.

## 3. Daily use

- Sync before editing on the other device. If the same note is edited on both before a sync,
  Remotely Save keeps the newer one.
- App settings (`.obsidian/`) don't sync by default. That's fine.
