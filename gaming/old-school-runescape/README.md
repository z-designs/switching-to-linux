# Running RuneLite via Steam on Linux (Jagex Account)

> **Tested on:** Fedora 41, Steam (Flatpak)  
> **Difficulty:** Intermediate  
> **Requirements:** Access to a Mac or Windows machine (temporarily)

This guide walks you through replacing the default OSRS Steam client with RuneLite, while keeping your Jagex account login working — and your playtime tracked on your Steam profile.

---

## Why is this necessary?

The Jagex Launcher has no official Linux support, and the Steam version of OSRS uses an embedded browser for Jagex account login that is too outdated to work on Linux through Proton. This guide works around both issues.

---

## Prerequisites

- Steam installed (Flatpak or native)
- Old School RuneScape installed through Steam
- RuneLite Windows installer — download from [runelite.net](https://runelite.net)
- Temporary access to a **Mac or Windows** machine to generate credentials

---

## Step 1: Install RuneLite through Steam

1. Download the **RuneLite Windows installer** (`.exe`) from [runelite.net](https://runelite.net)
2. In Steam go to **Games → Add a Non-Steam Game** and add the RuneLite installer `.exe`
3. Make sure **Proton is enabled** for it, then hit Play — this runs the installer through Proton
4. Click through the installer until RuneLite is fully installed

---

## Step 2: Find the Installed RuneLite Files

Search for the installed `RuneLite.exe`:

```bash
find ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/compatdata/ -name "RuneLite.exe" 2>/dev/null
```

> **Note:** If you installed Steam natively (not Flatpak), the path starts with `~/.local/share/Steam/` instead.

It will typically be at:
```
~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/compatdata/<ID>/pfx/drive_c/users/steamuser/AppData/Local/RuneLite/
```

---

## Step 3: Replace osclient.exe with RuneLite

The OSRS Steam client launches whatever is named `osclient.exe` from this folder:
```
~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Old School RuneScape/bin/win64/
```

1. **Move all RuneLite files** from the AppData folder into the `win64` folder above
2. **Rename** the original `osclient.exe` to `osclient-old.exe` as a backup
3. **Rename** `RuneLite.exe` to `osclient.exe`

Now pressing Play in Steam will launch RuneLite instead of the vanilla client.

---

## Step 4: Generate Your Jagex Credentials

You need to generate a credentials file on a Mac or Windows machine once.

### On Mac
1. Download and install the Jagex Launcher from [jagex.com](https://www.jagex.com/en-GB/launcher)
2. Log in with your Jagex account and launch OSRS via RuneLite
3. Wait until you reach the **game lobby**
4. Find the credentials file at:
```
~/.runelite/credentials.properties
```

### On Windows
1. Install the Jagex Launcher and RuneLite, log in and reach the game lobby
2. Find the credentials file at:
```
C:\Users\<YourName>\.runelite\credentials.properties
```

---

## Step 5: Copy the Credentials to Linux

Create the target folder:
```bash
mkdir -p "$HOME/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/compatdata/1343370/pfx/drive_c/users/steamuser/.runelite/"
```

Copy `credentials.properties` into that folder. You can use a USB stick, email, or any file transfer method you prefer.

> **Note:** The Steam App ID for OSRS is `1343370`. If your compatdata folder is named differently, double check which folder belongs to OSRS.

---

## Step 6: Launch OSRS via Steam

Hit **Play** on Old School RuneScape in Steam. RuneLite should launch and log you in automatically using your Jagex credentials — no Jagex Launcher needed!

---

## Troubleshooting

**RuneLite doesn't log in automatically**  
Double check the credentials file is placed in the `.runelite` folder from Step 5, not somewhere else.

**RuneLite keeps showing the installer on launch**  
Make sure you moved the installed RuneLite files and renamed `RuneLite.exe` to `osclient.exe` correctly.

**Game launches but crashes immediately**  
Try removing any leftover non-Steam game entries for the RuneLite installer from your Steam library.

---

## Notes

- Your playtime will show on your public Steam profile as normal
- If RuneLite updates and breaks things, repeat Steps 1–3 with the new installer
- This was tested with Steam as a Flatpak — native Steam installs may have slightly different paths