# Codex Desktop GUI on Termux-X11 & Debian PRoot

This repository provides a step-by-step guide for AI Agents and developers to build, install, and run the official **OpenAI Codex Desktop GUI** inside a hardware-accelerated desktop environment (e.g., XFCE4) on Android via **Termux-X11** and **Debian PRoot**.

---

## 📋 Prerequisites

Ensure your host Termux and graphical environment are configured:
* **Termux App**: F-Droid debug build.
* **Termux-X11**: Display server app running on Android.
* **XFCE4 Desktop**: Running on Termux host with `DISPLAY=:0`.
* **Debian PRoot container**: Installed and updated:
  ```bash
  pkg install proot-distro -y
  proot-distro install debian
  ```

---

## 🛠️ Step-by-Step Installation Guide

Follow these steps from the beginning to compile and install the Codex GUI.

### Step 1: Install `sudo` inside the Debian Guest
The build scripts require `sudo` to automate package installs. Since PRoot runs as `root` by default, install `sudo` to satisfy dependency scripts:
```bash
proot-distro login debian -- apt-get update && proot-distro login debian -- apt-get install -y sudo
```

### Step 2: Clone the Port Wrapper Repository
Clone the unofficial Codex Linux packaging system on the host:
```bash
git clone https://github.com/ilysenko/codex-desktop-linux.git ~/codex-desktop-linux
```

### Step 3: Install Package Dependencies
Run the dependency installer inside the Debian container. This sets up packaging tools (`dpkg-deb`), `7z` (for APFS DMG extraction), Node.js, and compiler libraries:
```bash
proot-distro login debian -- make -C ~/codex-desktop-linux bootstrap-native
```

### Step 4: Build the Debian Package
Since Android Rust/Cargo toolchains default to Android targets (`aarch64-linux-android`) and fail to resolve `-llog` and `-lunwind` inside PRoot, package the app **without the update manager** by passing `PACKAGE_WITH_UPDATER=0`:
```bash
proot-distro login debian -- env PACKAGE_WITH_UPDATER=0 make -C ~/codex-desktop-linux deb
```
This script will:
1. Download the upstream macOS `Codex.dmg`.
2. Extract the `app.asar` workspace.
3. Download the matching Linux ARM64 Electron binary framework.
4. Compile the native Node bindings (`better-sqlite3` and `node-pty`) for Electron.
5. Package the assets into a `.deb` file inside `~/codex-desktop-linux/dist/`.

### Step 5: Install the Package & Resolve Guest Libraries
Install the package inside Debian and resolve the missing GTK, ALSA, and NSS graphical/audio library dependencies:
```bash
proot-distro login debian -- dpkg -i /data/data/com.termux/files/home/codex-desktop-linux/dist/codex-desktop_*.deb
proot-distro login debian -- apt-get install -y -f
```

### Step 6: Create the Host Wrapper Script
Create a launcher script on the Termux host at `/data/data/com.termux/files/usr/bin/codex-desktop` to map variables and start the GUI:
```bash
cat << 'EOF' > /data/data/com.termux/files/usr/bin/codex-desktop
#!/data/data/com.termux/files/usr/bin/bash
export DISPLAY=:0
export PULSE_SERVER=127.0.0.1
exec proot-distro login debian --shared-tmp -- env DISPLAY=:0 PULSE_SERVER=127.0.0.1 /usr/bin/codex-desktop --no-sandbox "$@"
EOF
chmod +x /data/data/com.termux/files/usr/bin/codex-desktop
```

### Step 7: Configure the Desktop Shortcut & Icon
Copy the application icon to the host and create the launcher desktop entry for XFCE4:
```bash
# Stage the application icon
mkdir -p ~/.local/share/pixmaps
cp /data/data/com.termux/files/usr/var/lib/proot-distro/containers/debian/rootfs/opt/codex-desktop/.codex-linux/codex-desktop.png ~/.local/share/pixmaps/codex-desktop.png

# Create the Desktop entry
cat << 'EOF' > ~/Desktop/codex-desktop.desktop
[Desktop Entry]
Version=1.0
Type=Application
Name=Codex
Comment=OpenAI Codex Desktop GUI
Exec=/data/data/com.termux/files/usr/bin/codex-desktop %U
Icon=/data/data/com.termux/files/home/.local/share/pixmaps/codex-desktop.png
Terminal=false
Categories=Development;IDE;
StartupNotify=true
StartupWMClass=Codex
EOF
chmod +x ~/Desktop/codex-desktop.desktop
```

---

## 🚀 Running Codex Desktop GUI

1. Start your X11/XFCE4 session and open the **Termux-X11 companion app** on your Android device.
2. Double-click the **Codex** shortcut icon on your desktop (or execute `codex-desktop` in the host terminal).
