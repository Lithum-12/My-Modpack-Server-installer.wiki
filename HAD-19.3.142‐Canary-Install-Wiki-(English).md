# Hope And Despair Server Setup Guide

## Preface

> 📣 This tutorial might be outdated. Please check your modpack version.

> ⚠️ This guide only applies to version 19.3.142-Canary. Do not mix versions.

Official server support has been available since version 19.3.104/141.

The server is based on **Forge 1.20.1-47.4.13**, bundled with a mod list and configuration files synchronized with the client. No manual mod selection or configuration is required — it works out of the box. This guide provides automated deployment scripts for both Windows and Linux. The script will handle Forge installation, modpack deployment, client-only mod removal, and resourcepack/shaderpack cleanup in sequence. In most cases, simply run the script and wait for it to finish.

If your network cannot access GitHub or the Forge website, the script supports skipping files that already exist. You can download them manually in advance and place them in the server folder — the script will not re-download them.

### Version Compatibility

| Modpack | Forge | Script |
|:---:|:---:|:---:|
| 19.3.104/141 | 47.4.13 | 1.1, 1.3 |
| 19.3.142-Canary | 47.4.13 | 2.1, 2.8, 2.11 |

## Prerequisites

### System Requirements

**Minimum**

Running below minimum specs will significantly impact server stability. This configuration can only support 2 players comfortably.

Some older Linux distributions do not include Java 17 by default and will require manual installation.

- Dual-core processor, 2.2 GHz or above
- 4 GB RAM, with 2.5 GB allocated to Java
- 5 GB storage, SSD recommended
- Windows 8 / Server 2012 or later, 64-bit
- Ubuntu 16.04 / CentOS 7 / Debian 10 / Rocky Linux 7 or later, 64-bit

**Recommended**

With default settings, this configuration can support 10 players comfortably.

- AMD Ryzen 5 5600, 4.2 GHz, 6 cores
- 16 GB DDR4 3200 MT/s
- 250 GB SSD
- Windows Server 2022
- Ubuntu 22.04 LTS

### Install Java

The server requires **Java 17 or later**.

Open a terminal or command prompt and run:

```
java -version
```

If the version is 17 or above, you're good to go. If the command is not found, download and install Java 17 from [Adoptium](https://adoptium.net/). Make sure to check "Add to PATH" during installation.

### Create a Server Folder

Create a new folder as the server directory. Follow these naming rules:

- ✅ Use only English letters, numbers, and underscores, e.g. `HopeAndDespair_Server`
- ❌ No Chinese characters
- ❌ No spaces or special characters other than underscores

> ⚠️ **Avoid placing the folder on the C: drive root.** Use D: or another drive to avoid UAC and directory permission issues.

---

## Windows Deployment

### 1. Download Files

Download the required files from the links below:

**Required:**
- [AutoRun.bat v2.11](https://github.com/Lithum-12/My-Modpack-Server-installer/blob/main/HopeAndDespair_Server/19.3.142-Canary/AutoRun.bat)

**Optional — download in advance if your network is unstable (the script will skip existing files):**
- [mrpack-install v0.16.10](https://github.com/nothub/mrpack-install/releases/download/v0.16.10/mrpack-install-windows.exe)
- [Forge 1.20.1-47.4.13 Installer](https://maven.minecraftforge.net/net/minecraftforge/forge/1.20.1-47.4.13/forge-1.20.1-47.4.13-installer.jar)

### 2. Organize Files

Place the downloaded files into the server folder as shown:

```
HopeAndDespair_Server\
    AutoRun.bat
    mrpack-install-windows.exe        ← Optional, place here if downloaded manually
    forge-1.20.1-47.4.13-installer.jar  ← Optional, place here if downloaded manually
```

### 3. Run the Script

Double-click `AutoRun.bat` to run it.

> ⚠️ If the folder is on the C: drive, right-click and select **Run as administrator**.
> If any step fails, the script will stop automatically and display a `Failed` message.

Verify the script version matches the modpack version, then enter Y to begin deployment.

The script will execute the following steps in order:

1. Download mrpack-install (skipped if already exists)
2. Download Forge installer (skipped if already exists)
3. Install Forge server
4. Download modpack from Modrinth (skipped if already exists)
5. Deploy mods and configuration files
6. Remove client-only mods
7. Remove resourcepacks and shaderpacks

Deployment is complete when you see:

```
Done. Run run.bat to start the server.
```

If you see `Failed` or the following warning, re-run the script:

```
Warn: One or more files failed to download, server may be missing some mods or configs.
```

### 4. Accept the EULA

Open `eula.txt` in the server folder with a text editor, change:

```
eula=false
```

to:

```
eula=true
```

Save and close the file.

### 5. Start the Server

Double-click `run.bat`.

The first launch may take a few minutes as Forge loads all mods. The server is ready when you see:

```
[Server thread/INFO]: Done! For help, type "help"
```

The server may output the following error during startup:

```
[Date] [Quark Contributor Loading Thread/ERROR] [quark/]: Failed to load patreon information
java.net.SocketTimeoutException: Connect timed out
	at sun.nio.ch.NioSocketImpl.timedFinishConnect(NioSocketImpl.java:551) ~[?:?]
	at sun.nio.ch.NioSocketImpl.connect(NioSocketImpl.java:602) ~[?:?]
	at java.net.SocksSocketImpl.connect(SocksSocketImpl.java:327) ~[?:?]
	at java.net.Socket.connect(Socket.java:633) ~[?:?]
```

This is caused by Quark's contributor list being inaccessible from mainland China. It runs asynchronously and will not freeze the server.

---

## Linux Deployment

### 1. Download Files

Download in advance if your network is unstable.

**Required:**

AutoRun.sh, version 2.11

```bash
wget https://github.com/Lithum-12/My-Modpack-Server-installer/raw/main/HopeAndDespair_Server/AutoRun.sh
```

**Optional — download in advance if your network is unstable:**

mrpack-install, version 0.16.10

```bash
wget https://github.com/nothub/mrpack-install/releases/download/v0.16.10/mrpack-install-linux
```

Forge Installer, version 1.20.1-47.4.13

```bash
wget https://maven.minecraftforge.net/net/minecraftforge/forge/1.20.1-47.4.13/forge-1.20.1-47.4.13-installer.jar
```

### 2. Organize Files

Check your current directory:

```bash
ls
```

It should look like this:

```
HopeAndDespair_Server/
    AutoRun.sh
    mrpack-install-linux              ← Optional, place here if downloaded manually
    forge-1.20.1-47.4.13-installer.jar  ← Optional, place here if downloaded manually
```

### 3. Run the Script

```bash
chmod +x AutoRun.sh
./AutoRun.sh
```

Deployment is complete when you see:

```
Done. Run run.sh to start the server.
```

If you see `Failed` or the following warning, re-run the script:

```
Warn: One or more files failed to download, server may be missing some mods or configs.
```

If the server files are in a root-owned directory, run with `sudo` to avoid permission issues.

### 4. Accept the EULA

```bash
echo "eula=true" > eula.txt
```

### 5. Start the Server

It is recommended to use `screen` or `tmux` so the server keeps running after your SSH session ends.

```bash
chmod +x run.sh
./run.sh
```

The first launch may take a few minutes. The server is ready when you see:

```
[Server thread/INFO]: Done! For help, type "help"
```

---

## Connecting to the Server

- **LAN:** Other players connect using `<your local IP>:25565`
- **Public:** Configure port forwarding on your router (TCP port 25565), or use a tool like frp for tunneling

---

## FAQ

**Q: The script stopped with a `Failed` error.**  
Check your network connection or try a different network, then re-run the script. Already downloaded files will be skipped.

**Q: `java` is not recognized as a command.**  
Java is not installed or not added to PATH. Install Java 17 and make sure to check "Add to PATH" during installation. Re-open the terminal after installation and try again.

**Q: Players cannot connect after the server starts.**  
Check that port 25565 (TCP) is allowed through your firewall. For public access, also configure port forwarding on your router.

**Q: The server crashes on startup.**  
Check `logs/latest.log` in the server directory and report it in this repository.

**Q: Deployment shows "Warn: One or more files failed to download".**  
Some mods failed to download due to network issues and may be missing. Re-run the script to retry — already downloaded files will not be re-downloaded.
