# Windows 11 Home to Pro upgrade scripts

Two PowerShell scripts that upgrade computers from Windows 11 Home to Windows 11 Pro, then activate them with a volume license key. They're written for IT support staff and junior system administrators.

| Script | What it does |
| --- | --- |
| `inPlaceUpgrade.ps1` | Asks for the Windows 11 Pro ISO, mounts it, runs the in-place upgrade, and restarts the computer |
| `postUpgradeActivation.ps1` | Asks for the volume license key, applies it, activates Windows, and restarts the computer |

Both scripts log each step, so failed upgrades are easier to troubleshoot.

## Why two scripts

Computers that ship with Windows 11 Home often have an OEM license tied to the hardware. Going straight from that OEM Home edition to Pro with a volume license key can cause conflicts and activation errors.

Running an in-place upgrade from an ISO first avoids those conflicts. The computer is then ready for the volume license key.

## Before you start

- Save the Windows 11 Pro ISO somewhere the computer can reach.
- Have your volume license key ready.
- Save any open work, because both scripts restart the computer.

## Run the upgrade

1. Download both scripts from this repository.
2. Open PowerShell as an administrator.
3. If scripts are blocked, allow them for your user:

   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

4. Go to the folder with the scripts and run the upgrade:

   ```powershell
   cd C:\Path\To\Script
   .\inPlaceUpgrade.ps1
   ```

5. Enter the full path to the ISO when asked.

The log is saved to `C:\UpgradeLogs\inPlaceUpgrade.log`.

## Activate Windows

1. After the restart, open PowerShell as an administrator again.
2. Run the activation script:

   ```powershell
   cd C:\Path\To\Script
   .\postUpgradeActivation.ps1
   ```

3. Enter the volume license key when asked.

The log is saved to `C:\UpgradeLogs\postUpgradeActivation.log`.
