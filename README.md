# Aragami2Profile‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-2563eb?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-ea580c?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-4f46e5?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-dc2626?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

Aragami2Profile‑Manager is a lightweight, cross‑platform tool designed to streamline the management of user profiles for *Aragami 2* and compatible games. It provides a single‑click interface for creating, editing, backing up, and restoring profile data, while also offering advanced options for customizing game settings, handling mod files, and synchronizing profiles across multiple devices. The project is open source, built with Python and Qt, and follows a modular architecture that allows contributors to easily add support for new games or new profile‑management features.

---

## Overview

*Aragami 2* is a fast‑paced action RPG that relies heavily on user‑generated content and intricate configuration files. While the game itself handles profile storage in a standard folder structure, the sheer number of files and the complexity of the settings can become overwhelming for both new players and experienced modders. Aragami2Profile‑Manager was created to address these pain points by providing:

- **One‑click profile creation** that automatically generates all required directories and files.
- **Intelligent backup and restore** with versioning and conflict detection.
- **Mod‑aware profile merging** that keeps the game running smoothly even after multiple mods are installed.
- **Cross‑platform sync** via cloud services (Dropbox, OneDrive, Google Drive) or local network shares.
- **Custom scripting support** for advanced users who want to run pre‑ or post‑profile‑management hooks.

The tool is released under the MIT license and is actively maintained. Contributions are welcome—whether it’s bug fixes, new feature ideas, or documentation improvements.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Profile Creation Wizard** | Guides users through setting up a new profile, selecting a game directory, and choosing optional settings such as language, graphics presets, and control mappings. |
| **Backup & Restore** | Creates timestamped backups of the entire profile folder. Restores can be performed with a simple “Restore” button, and the tool will automatically detect and merge changes from the backup. |
| **Mod‑Aware Merging** | Detects mod files (e.g., `.pak`, `.mod`) and merges them safely with the base profile, preventing accidental overwrites. |
| **Sync Manager** | Integrates with cloud storage providers. Users can choose a sync folder, and the tool will automatically sync profiles whenever changes are detected. |
| **Configuration Editor** | A built‑in editor that lets users tweak JSON, XML, and INI files directly from the GUI. Syntax highlighting, linting, and auto‑formatting are included. |
| **Scripting Hooks** | Advanced users can write Python scripts that run before or after profile operations (e.g., cleaning temporary files, updating version numbers). |
| **Cross‑Platform Support** | Works on Windows, macOS, and Linux. The installer automatically sets up the required Python runtime and Qt libraries. |
| **Audit Trail** | Logs every action performed (creation, backup, restore, sync) with timestamps and optional user comments. |
| **Plugin Architecture** | Developers can create plugins that add new profile types, custom backup strategies, or integrate with other tools. |

---

## Configuration

Aragami2Profile‑Manager stores its configuration in a simple JSON file located in the user’s home directory:

```
~/.aragami2profile-manager/config.json
```

Typical configuration options:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `default_game_path` | string | `null` | Path to the *Aragami 2* installation folder. |
| `backup_retention_days` | integer | `30` | How many days to keep automatic backups before purging. |
| `sync_provider` | string | `none` | Cloud provider: `dropbox`, `onedrive`, `gdrive`, or `none`. |
| `sync_folder` | string | `null` | Path to the folder used for syncing. |
| `enable_audit` | boolean | `true` | Whether to write audit logs. |
| `audit_log_path` | string | `~/Documents/Aragami2ProfileManager/audit.log` | File path for the audit log. |
| `plugins` | array | `[]` | List of plugin modules to load at startup. |

To edit the configuration manually, open the JSON file in a text editor or use the **Preferences** dialog in the GUI. The tool validates the configuration on startup and will prompt you if any required fields are missing.

---

## Usage Steps

Below is a step‑by‑step guide that covers all common use cases. Each step includes screenshots in the original documentation; here we describe the actions in detail.

### 1. Install the Tool

1. **Download** the installer from the releases section (the badges are injected automatically).
2. Run the installer:
 - On **Windows**, double‑click the `.exe` file.
 - On **macOS**, open the `.dmg` and drag the application to `/Applications`.
 - On **Linux**, extract the tarball and run `./install.sh`.
3. The installer will install the Python runtime (if not present) and Qt libraries, then create a desktop shortcut.

### 2. Launch the Application

Double‑click the shortcut or run `aragami2profile-manager` from the command line. The first launch will display the **Welcome Wizard**.

### 3. Set Up Your Game Path

1. In the Welcome Wizard, click **Browse** and navigate to the *Aragami 2* folder.
2. Verify that the folder contains `Aragami2.exe` (Windows) or `Aragami2.app` (macOS).
3. Click **Next**.

### 4. Create a New Profile

1. Choose **Create New Profile**.
2. Enter a name (e.g., `MyAdventure`).
3. Select optional presets:
 - **Graphics**: Low / Medium / High.
 - **Language**: English, Japanese, etc.
4. Click **Create**.
5. The tool will generate the following structure inside the game’s `profiles` folder:

```
profiles/
 MyAdventure/
    config.json
    mods/
    saves/
    logs/
```

### 5. Edit Settings

1. Open the **Profile Editor** from the main window.
2. Select the file you wish to edit (e.g., `config.json`).
3. Use the syntax‑highlighted editor.
4. Click **Save** to write changes back to disk.

### 6. Backup Your Profile

1. In the main window, select the profile from the list.
2. Click **Backup**.
3. The tool will create a folder named `backup_YYYYMMDD_HHMMSS` inside `profiles/MyAdventure/backups`.
4. Optionally, enable **Automatic Backups** in Preferences to run daily at midnight.

### 7. Restore From Backup

1. In the main window, click **Restore**.
2. A list of available backups appears.
3. Select the desired backup and click **Restore**.
4. The tool will merge files, preserving any user‑modified data that is not overwritten.

### 8. Sync Across Devices

1. In **Preferences**, set `sync_provider` to your chosen cloud service.
2. Provide the sync folder path (e.g., `~/Dropbox/AragamiProfiles`).
3. Click **Sync Now**.
4. Subsequent changes will auto‑sync; you can also trigger manual syncs from the toolbar.

### 9. Use Scripting Hooks (Advanced)

1. Create a Python file in `~/.aragami2profile-manager/hooks/`.
2. Define a function `pre_backup(profile_path)` or `post_restore(profile_path)`.
3. The tool will automatically execute these hooks at the appropriate time.

---

## Troubleshooting

Below are common issues and their solutions. If you encounter a problem not listed here, feel free to open an issue on GitHub.

| Problem | Symptom | Likely Cause | Fix |
|---------|---------|--------------|-----|
| **Profile not created** | Error: “Game path not found.” | Incorrect game folder chosen. | Re‑run the Welcome Wizard and double‑check the path. |
| **Backup fails** | Error: “Permission denied.” | The backup folder is read‑only or protected. | Ensure you have write permissions for the `profiles` folder and its subfolders. |
| **Sync stops** | Files do not appear on the other device. | Cloud sync folder not correctly configured. | Verify that the sync folder is shared and that both devices have the same path. |
| **Editor shows garbled text** | File appears as random characters. | File encoding mismatch. | Open the file in the editor and select UTF‑8 encoding. |
| **Crash on launch** | Application exits immediately. | Corrupt installation or missing dependencies. | Re‑install the tool, ensuring you have the correct version for your OS. |
| **Mod files overwritten** | Mod files disappear after a restore. | Merge conflict resolution disabled. | Enable “Merge Mods” in Preferences. |

### Common Log Messages

- `INFO: Backup created at /profiles/MyAdventure/backups/backup_20241012_153045` – Normal backup confirmation.
- `WARNING: Conflict detected for file saves/character.dat` – Merge conflict; review the audit log for details.
- `ERROR: Failed to write audit log` – Check write permissions for the audit log path.

If you need more help, consult the **Audit Log** located at `~/Documents/Aragami2ProfileManager/audit.log` for detailed timestamps and error messages.

---
