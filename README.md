# UbSploit — Ubuntu Post-Installation Guide

**UbSploit** is a comprehensive post-installation setup for pentesters, hackers, and developers who use Ubuntu as their primary operating system.

It automates the configuration of a powerful, modern, and secure environment — installing programming languages, IDEs, productivity suites, pentesting and hacking tools, and system enhancements — all optimized to improve efficiency, performance, and daily workflow reliability.

Follow these steps in order to transform a fresh Ubuntu installation into a ready-to-code workstation.

* * *

# 1. Clean Up the Distribution

Remove unwanted applications and leftover packages to keep your Ubuntu installation lean. This tutorial walks you through uninstalling LibreOffice, cleaning unused dependencies and caches, and checking for residual user settings before moving on to broader system maintenance. Review each removal step before confirming.

## 1.1 Completely Remove LibreOffice

First, identify all installed packages related to LibreOffice:

```bash
dpkg -l | grep -i libreoffice
```

Review the results, then remove the LibreOffice package family:

```bash
sudo apt -y purge 'libreoffice*'
```

Remove dependencies that are no longer needed and clean the package cache:

```bash
sudo apt -y autoremove --purge
sudo apt -y clean
```

Run the package search again to confirm that LibreOffice packages are gone:

```bash
dpkg -l | grep -i libreoffice
```

If the command returns no matching packages, no installed package with “libreoffice” in its name remains.

You can also check for LibreOffice configuration and cache folders in your home directory:

```bash
ls -d ~/.config/libreoffice ~/.cache/libreoffice ~/.local/share/libreoffice 2>/dev/null
```

If you no longer need these settings, remove them:

```bash
rm -rf ~/.config/libreoffice ~/.cache/libreoffice ~/.local/share/libreoffice
```

> **Warning:** The last command permanently deletes your LibreOffice user settings and data stored in those folders. Review the paths before running it.

## 1.2 Remove Unnecessary Packages and Cache Files

Use APT to remove orphaned packages and their configuration files:

```bash
sudo apt -y autoremove --purge
```

Then clean cached package files:

```bash
sudo apt -y clean
sudo apt -y autoclean
```

These commands can free disk space, but review APT's proposed changes before confirming any package removal.

* * *

# 2. Remove Snap Completely

Snap is a universal Linux package format developed by Canonical, the company behind Ubuntu. Snap applications run in sandboxed environments and bundle many of their dependencies. This can simplify application distribution and help newer software run on older Linux releases, but some users prefer traditional APT packages or other packaging systems.

## 2.1 Remove Snap Applications

Start by listing the Snap applications currently installed:

```bash
snap list
```

Remove applications individually, replacing the example package name with the one you want to uninstall:

```bash
snap remove --purge firefox
```

You can also remove several packages in one command by listing their names. For example:

```bash
snap remove --purge bare canonical-livepatch desktop-security-center firefox firmware-updater
```

To remove all listed Snap applications except the `snapd` package, use:

```bash
sudo snap remove --purge $(snap list | awk 'NR>1 && $1!="snapd" {print $1}')
```

Once the other Snap packages have been removed, remove the Snap daemon:

```bash
sudo snap remove --purge snapd
sudo apt -y purge --autoremove snapd
```

Finally, remove leftover Snap directories:

```bash
rm -rf ~/snap
sudo rm -rf /snap /var/snap /var/lib/snapd /var/cache/snapd
```

> **Warning:** These steps remove Snap applications and data. Make sure you have backed up anything you want to keep. The bulk-removal command should be reviewed before running.

## 2.2 Prevent Snap from Being Reinstalled with APT Pinning

Ubuntu may install Snap versions of applications such as Firefox, Chromium, or Thunderbird when you request certain packages through APT. This can happen because some repository packages act as transition packages that install the Snap version.

To discourage APT from reinstalling `snapd`, create a package-preferences file that assigns it a negative priority.

Run this command to create the configuration file:

```bash
sudo tee /etc/apt/preferences.d/snapd << 'EOF'
Package: snapd
Pin: release o=Ubuntu
Pin-Priority: -1
EOF
```

Update the package lists so APT reads the new preference:

```bash
sudo apt -y update
```

APT pinning can prevent packages from being selected from the specified repository, but it may also affect software that depends on Snap. Review package behavior if you later need Snap again.

* * *

# 3. Optimize System Performance

Tune selected Linux memory settings and review system limits to make your configuration more predictable. This section explains how to inspect RAM and swap usage, adjust swappiness, apply kernel parameters, and verify each change—while separating capacity and security settings from actual performance improvements. Compare behavior before and after.

## 3.1 Check RAM and Swap Usage

Before changing memory settings, check your current RAM, swap usage, and swappiness value:

```bash
free -h
swapon --show
cat /proc/sys/vm/swappiness
```

Use this output to understand whether your system is under memory pressure and whether swap is currently configured.

## 3.2 Set a Lower Swappiness Value

On a system with an SSD and sufficient RAM (for example, 8–16 GB or more), you can experiment with a swappiness value of `10`. This may reduce how readily Linux swaps memory, but it is not guaranteed to improve performance on every workload.

Create a configuration file for the selected kernel parameters:

```bash
sudo tee /etc/sysctl.d/99-customperf.conf << 'EOF'
# Memory management
vm.swappiness=10

# Memory pressure handling
vm.vfs_cache_pressure=100

# Increase file descriptor capacity
fs.file-max=2097152

# Restrict access to kernel logs
kernel.dmesg_restrict=1

# Restrict kernel pointer exposure
kernel.kptr_restrict=2

# Restrict ptrace scope
kernel.yama.ptrace_scope=1
EOF
```

Apply the configuration files:

```bash
sudo sysctl --system
```

### Verify the Applied Settings

Check each value to confirm that the system applied your configuration:

```bash
sysctl vm.swappiness
sysctl vm.vfs_cache_pressure
sysctl fs.file-max
sysctl kernel.dmesg_restrict
sysctl kernel.kptr_restrict
sysctl kernel.yama.ptrace_scope
```

### Understand What Each Setting Does

| Parameter | Value | Purpose | 
| ----- | ----- | ----- | 
| `vm.swappiness` | 10 | Adjusts the kernel's tendency to use swap | 
| `vm.vfs_cache_pressure` | 100 | Retains the default inode/dentry cache reclaim behavior | 
| `fs.file-max` | 2097152 | Sets the system-wide file-handle limit | 

`vm.vfs_cache_pressure=100` is the Linux default. Writing it explicitly documents the intended setting rather than applying a performance tweak.

The `fs.file-max` parameter raises the system-wide file-handle ceiling. It is a capacity setting, not a direct speed improvement, and it does not automatically raise every process's file-descriptor limit.

The remaining parameters are security-hardening settings:

| Setting | Benefit | Consideration | 
| ----- | ----- | ----- | 
| `dmesg_restrict=1` | Restricts unprivileged access to kernel logs | Some troubleshooting commands require `sudo` | 
| `kptr_restrict=2` | Limits exposure of kernel addresses | Helps reduce information disclosure | 
| `ptrace_scope=1` | Restricts process tracing by other users | Some debugging and analysis tools may need adjustment | 

These settings primarily improve security, not performance. If you need to debug processes or study kernel behavior, you may need to temporarily adjust the relevant setting.

* * *

# 4. Enable Scheduled SSD TRIM

Check whether Ubuntu's periodic TRIM service is enabled and activate it if needed. TRIM helps an SSD manage blocks that are no longer in use, supporting efficient storage maintenance over time. This tutorial shows how to verify the timer and enable its scheduled operation. No aggressive manual optimization is required.

## 4.1 Check and Enable the TRIM Timer

Check the status of the scheduled TRIM service:

```bash
systemctl status fstrim.timer
```

If the timer is inactive, enable it and start it immediately:

```bash
sudo systemctl enable --now fstrim.timer
```

### Why Use Scheduled TRIM?

TRIM informs an SSD which storage blocks are no longer in use, allowing the drive to manage available space more effectively. Periodic TRIM is generally preferable to running aggressive or improvised storage optimizations. Use the operating system's scheduled maintenance unless you have a specific reason to change it.

* * *

# 5. Harden Network Security

Configure a host-based firewall to restrict unsolicited incoming network connections while maintaining normal outbound access. Review your active network services before applying strict rules.

## 5.1 Enable the UFW Firewall

Ubuntu includes UFW (Uncomplicated Firewall), a user-friendly interface for managing Netfilter firewall rules.

First, check the current firewall configuration:

```bash
sudo ufw status verbose
```

For a typical desktop workstation that should not accept unsolicited incoming connections, set the default policies to block incoming traffic and allow outgoing traffic:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
```

Review the active rules:

```bash
sudo ufw status numbered
```

## 5.2 Understand the Firewall Policy

This basic policy is intended to:

* Block incoming connections unless explicitly permitted.
* Reduce the network exposure of local services.
* Keep ordinary outgoing connections available.
* Make the firewall policy easy to review and maintain.

> **Warning:** If you use SSH, bridged virtual machines, local services, or networking labs that need to accept connections, adapt the firewall rules first. Do not apply a blanket blocking policy without understanding your network setup, you could interrupt remote access.

* * *

# 6. Perform General System Maintenance

Prepare Ubuntu for software installation by updating packages, removing obsolete files, and reviewing crash-reporting and thumbnail settings. These tutorial steps cover routine maintenance and a couple of troubleshooting options. Read each command carefully, since some actions remove files or temporarily change security protections.

## 6.1 Update and Clean the System

Update the package index, upgrade installed packages, and perform a distribution-level upgrade:

```bash
sudo apt -y update && sudo apt -y upgrade && sudo apt -y dist-upgrade
```

Remove packages that are no longer needed:

```bash
sudo apt -y autoremove
```

Clean cached package files:

```bash
sudo apt -y clean && sudo apt -y autoclean
```

Review APT's output, especially when it proposes removing packages, before proceeding.

## 6.2 Disable Apport Crash Reporting

First, inspect the crash-report directory to see whether crash files are present:

```bash
ls -la /var/crash
```

If you have reviewed the files and no longer need them, remove the crash files matching the command's target:

```bash
sudo rm -f /var/crash/*.crash
```

Disable Apport by changing its configuration:

```bash
sudo sed -i 's/^enabled=1/enabled=0/' /etc/default/apport
```

Crash reports can help diagnose recurring application failures and provide developers with useful information. Consider keeping reporting enabled if you regularly troubleshoot problems or submit bug reports.

## 6.3 Troubleshoot Thumbnail Generation

On some Ubuntu 24.04+ systems, Nautilus may fail to generate thumbnails because AppArmor restrictions affect unprivileged user namespaces. The following command temporarily relaxes that restriction, removes cached thumbnail-failure entries, and quits Nautilus so it can restart as needed.

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0 && rm -rf ~/.cache/thumbnails/fail/* && nautilus -q 2>/dev/null
```

This change is temporary and normally reverts after reboot unless you make it persistent.

> **Security note:** Relaxing an AppArmor-related restriction reduces a security boundary. Only use this workaround if you understand the trade-off and are troubleshooting the thumbnail issue. The cache-deletion portion removes failure-cache entries from your user profile.

## 6.4 Store Repository Keys

Create a directory to store APT repository keys if it doesn't exist:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
```

## 6.5 Update the Login Session Resolution Screen

Copy the current user monitor configuration to the GDM3 login manager so the login screen uses the same screen resolution, layout, and display settings as the active desktop session. This command places the `monitors.xml` file into the GDM configuration directory, ensuring external monitors, scaling, and resolution preferences are correctly applied before login.

```bash
if [ -f ~/.config/monitors.xml ];
then
    sudo mkdir -p /var/lib/gdm3/seat0/config/
    sudo cp ~/.config/monitors.xml /var/lib/gdm3/seat0/config/
    sudo chown gdm:gdm /var/lib/gdm3/seat0/config/monitors.xml
fi
```

* * *

# 7. System Libraries and Developer Packages

Build a development workstation by installing common libraries, fonts, programming languages, desktop utilities, and tools for containers and software development. Follow each subsection to install a specific group of packages, and skip anything you do not need to avoid unnecessary software and resource usage.

## 7.1 Install Essential Libraries

Install the libraries commonly required to build, compile, or run software:

```bash
sudo apt -y install libclang-dev libffi-dev libfuse2t64 libgl1 libssl-dev libudev-dev libutempter0 libxcb-cursor0 libxkbcommon-x11-0 zlib1g-dev
```

*(Note: On older Ubuntu releases prior to 24.04, replace `libfuse2t64` with `libfuse2`.)*

Packages such as `libclang-dev`, `libssl-dev`, and `zlib1g-dev` provide components used by development toolchains and software that relies on C/C++, encryption, or compression. Installing them helps avoid missing-dependency errors when building applications.

## 7.2 Install Fonts for Terminals and Editors

Install DejaVu and Powerline fonts for improved text readability and compatibility with customized terminal prompts:

```bash
sudo apt -y install fonts-dejavu fonts-powerline
```

## 7.3 Install Core Applications and Utilities

This package group provides the essential applications and command-line utilities required for everyday workstation use. It includes development tools, multimedia software, file management applications, desktop utilities, and general-purpose system components.

```bash
sudo apt -y install apt-transport-https build-essential ca-certificates curl easyeffects easytag ffmpeg filezilla flatpak gettext gimp \
git golang gparted hyphen-pl inkscape kdenlive keepassxc net-tools okular poedit pkg-config protobuf-compiler ruby-dev shutter software-properties-common \
software-properties-gtk sqlitebrowser subversion synaptic terminator trash-cli tree ubuntu-restricted-extras update-manager virtualbox vlc wget xbitmaps xterm zsh
```

## 7.4 Install GNOME Utilities

Install additional GNOME tools for disk management, monitoring, desktop customization, and related tasks:

```bash
sudo apt -y install gnome-disk-utility gnome-shell-extension-manager gnome-system-monitor gnome-system-tools gnome-tweaks gnome-weather
```

## 7.5 Install Python and Related Packages

Install Python 3 and commonly used libraries via APT for scripting, web development, data analysis, and scientific computing:

```bash
sudo apt -y install python3 python3-aiohttp python3-async-timeout python3-bs4 python3-click python3-cryptography python3-dateutil python3-dev python3-django python3-dns \
python3-docutils python3-flask python3-httpx python3-ipython python3-jinja2 python3-jsonschema python3-lxml python3-matplotlib python3-numpy python3-ollama python3-pandas \
python3-pil python3-pip python3-psutil python3-psycopg2 python3-pydantic python3-pyqt5 python3-pyqt6 python3-pytest python3-requests python3-scipy python3-seaborn \
python3-setuptools python3-sklearn python3-sqlalchemy python3-tk python3-torch python3-tqdm python3-venv python3-yaml python3-zipp
```

If you want a convenient `python` command name pointing to Python 3, install the official Ubuntu compatibility package rather than creating manual symlinks:

```bash
sudo apt -y install python-is-python3
```

> **Note on PEP 668 & `pip`:** Modern Ubuntu releases enforce PEP 668 to protect the system Python environment. Avoid running global `pip install` commands or symlinking global `pip`. Instead, create isolated virtual environments for your Python projects:
>
> ```bash
> python3 -m venv ~/myenv
> source ~/myenv/bin/activate
> ```

## 7.6 Install Java

Install both the Java Development Kit (JDK) and Java Runtime Environment (JRE):

```bash
sudo apt -y install default-jdk default-jre
```

## 7.7 Install Firefox

Install the official Firefox DEB package on Debian-based and Ubuntu-based Linux distributions using Mozilla's APT repository. This method provides direct access to the latest Firefox releases, security updates, and bug fixes through APT.

Import the Mozilla APT repository signing key:

```bash
wget -q "https://packages.mozilla.org/apt/repo-signing-key.gpg" -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
```

Next, add the Mozilla APT repository to your sources:

```bash
sudo tee /etc/apt/sources.list.d/mozilla.sources > /dev/null << 'EOF'
Types: deb
URIs: https://packages.mozilla.org/apt
Suites: mozilla
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/packages.mozilla.org.asc
EOF
```

Configure APT to prioritize packages from the Mozilla repository:

```bash
sudo tee /etc/apt/preferences.d/mozilla > /dev/null << 'EOF'
Package: *
Pin: origin packages.mozilla.org
Pin-Priority: 1000
EOF
```

Update your package list and install Firefox:

```bash
sudo apt -y update && sudo apt -y install firefox
```

## 7.8 Install Docker and Docker Compose

Docker provides isolated containers that help make application environments reproducible. Docker Compose manages multi-container applications.

Download Docker's repository signing key and make it readable by APT:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add Docker's repository for your Ubuntu release:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Update the package index and install Docker Engine, CLI tools, containerd, Buildx, and the Compose plugin:

```bash
sudo apt -y update && sudo apt -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

*(Optional)* Add your user to the `docker` group to run Docker commands without `sudo` (log out and back in to take effect):

```bash
sudo usermod -aG docker "$USER"
```

## 7.9 Customize the Terminal (Zsh, Powerlevel10k, eza, and Plugins)

This customization configures **Zsh**, adds the **Oh My Zsh** framework, enhances usability with autosuggestions and syntax highlighting, installs **Powerlevel10k**, and replaces the deprecated `exa` binary with **`eza`** (the actively maintained modern replacement).

**Default User**

```bash
mkdir -p ~/.local/share/fonts
wget -qO "/tmp/Meslo.zip" "https://github.com/ryanoasis/nerd-fonts/releases/latest/download/Meslo.zip"
unzip -qo /tmp/Meslo.zip -d ~/.local/share/fonts
fc-cache -fv
rm -f /tmp/Meslo.zip

# Install eza (modern replacement for exa)
wget -qO- "https://raw.githubusercontent.com/eza-community/eza/main/deb.asc" | sudo gpg --dearmor -o /etc/apt/keyrings/gierens.gpg
echo "deb [signed-by=/etc/apt/keyrings/gierens.gpg] http://deb.gierens.de stable main" | sudo tee /etc/apt/sources.list.d/gierens.list > /dev/null
sudo chmod 644 /etc/apt/keyrings/gierens.gpg /etc/apt/sources.list.d/gierens.list
sudo apt -y update && sudo apt -y install eza

# Install Oh My Zsh unattended
RUNZSH=no CHSH=no sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
sudo chsh -s "$(which zsh)" "$USER"

git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting"
git clone https://github.com/zsh-users/zsh-autosuggestions "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"

echo -e "\n# Start ZSH\nif [ -t 1 ]; then\n  exec zsh\nfi" >> ~/.bashrc
[ -f ~/.zshrc ] && mv ~/.zshrc ~/.zshrc.bak

cat <<'EOF' > ~/.zshrc
export ZSH="$HOME/.oh-my-zsh"
export ZSH_CUSTOM="$ZSH/custom"
ZSH_THEME="powerlevel10k/powerlevel10k"
plugins=(git zsh-syntax-highlighting zsh-autosuggestions)
alias ls='eza --icons'
alias ll='eza -l --icons'
alias la='eza -la --icons'
alias tree='tree -C'
source $ZSH/oh-my-zsh.sh
EOF
```

**System User (`root`)**

```bash
sudo bash -c '
mkdir -p /root/.local/share/fonts
wget -qO "/tmp/Meslo.zip" "https://github.com/ryanoasis/nerd-fonts/releases/latest/download/Meslo.zip"
unzip -qo /tmp/Meslo.zip -d /root/.local/share/fonts
fc-cache -fv
rm -f /tmp/Meslo.zip

RUNZSH=no CHSH=no sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git /root/.oh-my-zsh/custom/themes/powerlevel10k
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git /root/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-autosuggestions.git /root/.oh-my-zsh/custom/plugins/zsh-autosuggestions

echo -e "\n# Start ZSH\nif [ -t 1 ]; then\n  exec zsh\nfi" >> /root/.bashrc
[ -f /root/.zshrc ] && mv /root/.zshrc /root/.zshrc.bak

cat <<EOF > /root/.zshrc
export ZSH="/root/.oh-my-zsh"
export ZSH_CUSTOM="\$ZSH/custom"
ZSH_THEME="powerlevel10k/powerlevel10k"
plugins=(git zsh-syntax-highlighting zsh-autosuggestions)
alias ls="eza --icons"
alias ll="eza -l --icons"
alias la="eza -la --icons"
alias tree="tree -C"
source \$ZSH/oh-my-zsh.sh
EOF
'
```

Start Zsh in your current session:

```bash
exec zsh
```

## 7.10 Configure Powerlevel10k

After switching to Zsh, configure the **Powerlevel10k** theme to match your preferences:

```bash
p10k configure
```

* * *

# 8. Pentest and Hacking Tools

A curated collection of penetration testing, ethical hacking, network security, vulnerability assessment, digital forensics, and reverse-engineering tools for Ubuntu. Each category includes installation commands and descriptions to help security professionals build a practical toolkit for authorized security testing, research, and auditing.

## 8.1 Install Forensics Tools

```bash
sudo apt -y install afflib-tools autopsy dc3dd dcfldd ewf-tools exiftool ext3grep ext4magic extundelete foremost galleta grokevt guymager hashdeep mac-robber magicrescue mdbtools missidentify myrescue pasco plaso recoverdm recoverjpeg reglookup regripper rifiuti safecopy scalpel scrounge-ntfs sleuthkit ssdeep testdisk undbx vinetto wipe
```

**Included tools**

* `afflib-tools` — Advanced Forensics Format image utilities.
* `autopsy` — Graphical digital forensic investigation interface.
* `dc3dd` — Patched GNU dd with forensic hashing and error handling.
* `dcfldd` — Enhanced dd for forensic imaging and verification.
* `ewf-tools` — Examination and management of Expert Witness Format images.
* `exiftool` — File metadata extraction and analysis.
* `ext3grep` — Recovery of deleted files from ext3 filesystems.
* `ext4magic` — Recovery of deleted files from ext4 filesystems.
* `extundelete` — Recovery of deleted files from ext3/ext4 filesystems.
* `foremost` — File recovery using file headers and signatures.
* `galleta` — Internet Explorer cookie forensic analysis.
* `grokevt` — Windows Event Log (EVT) forensic parsing.
* `guymager` — GUI forensic imaging tool with verification.
* `hashdeep` — Recursive file hashing and integrity verification.
* `mac-robber` — Collects file metadata for forensic timelines.
* `magicrescue` — File carving by magic bytes.
* `mdbtools` — Microsoft Access database file analysis.
* `missidentify` — Identifies executable files by signature.
* `myrescue` — Data recovery from damaged disks.
* `pasco` — Internet Explorer cache (index.dat) analysis.
* `plaso` — Super-timeline forensic analysis framework.
* `recoverdm` — Recovery of data from damaged CD/DVD media.
* `recoverjpeg` — Recovery of JPEG images from raw media.
* `reglookup` — Windows registry forensic inspection.
* `regripper` — Windows registry forensic extraction.
* `rifiuti` — Windows Recycle Bin (INFO2) forensic parsing.
* `safecopy` — Data recovery from damaged media.
* `scalpel` — File carving and recovery.
* `scrounge-ntfs` — NTFS data recovery on damaged volumes.
* `sleuthkit` — Filesystem and disk-image forensic analysis.
* `ssdeep` — Fuzzy hashing and file similarity analysis.
* `testdisk` — Partition recovery and disk repair utilities.
* `undbx` — Outlook Express DBX mailbox recovery.
* `vinetto` — Windows Thumbs.db forensic extraction.
* `wipe` — Data sanitization utility.

## 8.2 Install Exploitation Tools

**Native Packages**

```bash
sudo apt -y install doona pocsuite3
```

**Metasploit**

Download the official Rapid7 installer script, inspect it before running, execute it, and clean up the temporary file:

```bash
wget -O "/tmp/metasploit" "https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb"
chmod +x /tmp/metasploit
sudo /tmp/metasploit
rm -f /tmp/metasploit
```

**Included tools**

* `doona` — Network service testing and protocol fuzzing.
* `metasploit` — Framework for developing and executing penetration testing exploits.
* `pocsuite3` — PoC/exploit development and verification framework.

## 8.3 Install Reconnaissance Tools

```bash
sudo apt -y install altdns arjun arp-scan arping assetfinder braa chaosreader cloud-enum dmitry dns2tcp dnsenum dnsmap dnsrecon dnstracer dnswalk fping ike-scan masscan nbtscan netdiscover netmask nmap onesixtyone p0f parsero recon-ng sipvicious sublist3r t50 thc-ipv6 udptunnel whois
```

**Included tools**

* `altdns` — Subdomain discovery through permutations.
* `arjun` — HTTP parameter discovery.
* `arp-scan` — ARP-based network host discovery.
* `arping` — ARP-level host reachability testing.
* `assetfinder` — Domain and subdomain discovery.
* `braa` — Mass SNMP scanning.
* `chaosreader` — Extracts session data from packet captures.
* `cloud-enum` — Cloud service enumeration.
* `dmitry` — Deepmagic information gathering tool.
* `dns2tcp` — DNS tunneling for TCP traffic.
* `dnsenum` — DNS enumeration and domain information gathering.
* `dnsmap` — Subdomain brute-forcing.
* `dnsrecon` — DNS reconnaissance and enumeration.
* `dnstracer` — Traces DNS delegation chains.
* `dnswalk` — DNS zone debugging and enumeration.
* `fping` — Fast parallel ICMP host probing.
* `ike-scan` — IKE/IPsec VPN host discovery.
* `masscan` — High-speed TCP port scanning.
* `nbtscan` — NetBIOS network discovery.
* `netdiscover` — Active/passive ARP network discovery.
* `netmask` — Network mask calculation utility.
* `nmap` — Network discovery, port scanning, and service detection.
* `onesixtyone` — Fast SNMP community string scanner.
* `p0f` — Passive OS fingerprinting.
* `parsero` — robots.txt and hidden directory enumeration.
* `recon-ng` — Modular reconnaissance framework.
* `sipvicious` — SIP service enumeration and auditing.
* `sublist3r` — Fast subdomain enumeration.
* `t50` — Network protocol fuzzing and stress testing.
* `thc-ipv6` — IPv6 attack and analysis toolkit.
* `udptunnel` — Tunnels TCP over UDP.
* `whois` — Domain registration and IP allocation information.

## 8.4 Install Persistence Tools

```bash
sudo apt -y install autossh openssh-server proxychains proxytunnel ptunnel screen sslh stunnel4 tmux
```

**Included tools**

* `autossh` — Automatic monitoring and restarting of SSH connections.
* `openssh-server` — Secure remote administration through SSH.
* `proxychains` — Redirects TCP connections through proxy chains.
* `proxytunnel` — Tunnels TCP through HTTP CONNECT proxies.
* `ptunnel` — ICMP tunneling.
* `screen` — Terminal session management.
* `sslh` — Multiplexes SSH/HTTPS on a single port.
* `stunnel4` — TLS wrapper for arbitrary TCP connections.
* `tmux` — Persistent terminal session management.

## 8.5 Install Credentials Tools

```bash
sudo apt -y install brutespray cewl changeme cmospwd creddump7 crunch fcrackzip hashcat hashid hashrat hydra john maskprocessor medusa ncrack ophcrack patator pdfcrack polenum rarcrack sbd sipcrack statsprocessor sucrack
```

**Included tools**

* `brutespray` — Automated credential testing across protocols.
* `cewl` — Custom wordlist generation.
* `changeme` — Default credential scanner.
* `cmospwd` — CMOS/BIOS password recovery.
* `creddump7` — Windows credential extraction (registry/hives).
* `crunch` — Custom wordlist generator.
* `fcrackzip` — ZIP archive password recovery.
* `hashcat` — Advanced password hash recovery and auditing.
* `hashid` — Password hash identification.
* `hashrat` — Hashing and hash-based file identification.
* `hydra` — Network authentication security testing.
* `john` — John the Ripper password auditing suite.
* `maskprocessor` — Hashcat mask/wordlist generator.
* `medusa` — Parallel authentication auditing framework.
* `ncrack` — Network authentication cracking.
* `ophcrack` — Windows password (LM/NTLM) cracker.
* `patator` — Multi-protocol brute-force tool.
* `pdfcrack` — PDF password recovery.
* `polenum` — Windows password policy enumeration.
* `rarcrack` — RAR/ZIP/7z password recovery.
* `sbd` — Secure backdoor / Netcat like encrypted shell.
* `sipcrack` — SIP authentication cracking.
* `statsprocessor` — Hashcat stats/mask processor.
* `sucrack` — su brute-forcing utility.

## 8.6 Install Privilege Tools

```bash
sudo apt -y install chkrootkit chntpw smbmap unhide yara
```

**Included tools**

* `chkrootkit` — Rootkit detection.
* `chntpw` — Windows registry/SAM password editor.
* `smbmap` — SMB share discovery and permission assessment.
* `unhide` — Detection of hidden processes and network ports.
* `yara` — Pattern-based identification of suspicious files and malware indicators.

## 8.7 Install Reporting Tools

```bash
sudo apt -y install asciidoctor cherrytree cutycapt pandoc
```

**Included tools**

* `asciidoctor` — Technical documentation and structured report publishing.
* `cherrytree` — Hierarchical notes and assessment documentation.
* `cutycapt` — Web page screenshot capture for reports.
* `pandoc` — Document conversion and report generation.

## 8.8 Install Reversing Tools

```bash
sudo apt -y install androguard apktool binwalk capstone-tool edb-debugger gdb ghex hexedit nyx radare2
```

**Included tools**

* `androguard` — Android APK/DEX reverse engineering.
* `apktool` — Android APK decoding/rebuilding.
* `binwalk` — Firmware and binary image analysis.
* `capstone-tool` — Multi-architecture disassembly framework.
* `edb-debugger` — Graphical debugger for Linux binaries.
* `gdb` — GNU debugger for program execution analysis.
* `ghex` — Graphical hexadecimal editor.
* `hexedit` — Terminal-based hexadecimal editor.
* `nyx` — Interactive debugger for reverse engineering.
* `radare2` — Reverse-engineering and binary-analysis framework.

## 8.9 Install Sniffing

```bash
sudo apt -y install bettercap bettercap-caplets bettercap-ui darkstat dsniff etherape ettercap-graphical mitmproxy netsniff-ng ngrep ssldump sslsniff sslsplit tcpdump tcpflow tcpreplay wireshark
```

**Configure non-root packet capture for Wireshark:**

```bash
sudo usermod -aG wireshark "$USER"
sudo setcap 'CAP_NET_RAW+eip CAP_NET_ADMIN+eip' /usr/bin/dumpcap
```

**Included tools**

* `bettercap-caplets` — Caplet scripts for Bettercap.
* `bettercap-ui` — Web UI for Bettercap.
* `bettercap` — CAN-bus and IPv4 and IPv6 networks reconnaissance and MITM attacks.
* `darkstat` — Network traffic statistics collector.
* `dsniff` — Network traffic analysis utilities.
* `etherape` — Graphical network traffic monitor.
* `ettercap-graphical` — Graphical network security testing framework.
* `mitmproxy` — Interactive HTTPS MITM proxy.
* `netsniff-ng` — High-performance packet sniffing toolkit.
* `ngrep` — Network packet inspection using pattern matching.
* `ssldump` — SSL/TLS traffic analysis.
* `sslsniff` — SSL/TLS interception tool.
* `sslsplit` — Transparent SSL/TLS interception proxy.
* `tcpdump` — Command-line packet capture and analysis.
* `tcpflow` — TCP stream reassembly.
* `tcpreplay` — Packet replay tool.
* `wireshark` — Graphical network protocol analyzer.

## 8.10 Install Vulnerability Tools

```bash
sudo apt -y install debsecan gsad gvm gvm-tools gvmd lynis notus-scanner openvas-scanner ospd-openvas pg-gvm rkhunter sploitscan testssl.sh
```

**Included tools**

* `debsecan` — Debian/Ubuntu security vulnerability reporting.
* `gsad` — Greenbone Security Assistant daemon (web UI).
* `gvm-tools` — GVM automation/CLI tools.
* `gvm` — Greenbone Vulnerability Management suite.
* `gvmd` — Greenbone Vulnerability Manager daemon.
* `lynis` — System security auditing and hardening assessment.
* `notus-scanner` — Greenbone Notus vulnerability scanner.
* `openvas-scanner` — OpenVAS vulnerability scanner engine.
* `ospd-openvas` — OSP daemon for OpenVAS.
* `pg-gvm` — PostgreSQL extension for GVM.
* `rkhunter` — Rootkit, backdoor, and suspicious-system activity detection.
* `sploitscan` — CVE information and exploit intelligence research.
* `testssl.sh` — SSL/TLS protocol and cryptographic configuration assessment.

## 8.11 Install Web Tools

**Native Packages**

```bash
sudo apt -y install cadaver dirb dirsearch ffuf gobuster httrack hurl nikto sqlmap wafw00f wapiti websploit weevely wfuzz whatweb
```

**Burp Suite Community Edition**

```bash
wget -O "/tmp/burpsuite.sh" "https://portswigger.net/burp/releases/download?product=community&type=Linux"
chmod +x /tmp/burpsuite.sh
sudo /tmp/burpsuite.sh
rm -f /tmp/burpsuite.sh
```

**WPScan**

```bash
gem install --user-install wpscan
GEM_BIN="$(ruby -e 'puts Gem.user_dir + "/bin"')"
grep -qxF "export PATH=\"$GEM_BIN:\$PATH\"" ~/.bashrc || echo "export PATH=\"$GEM_BIN:\$PATH\"" >> ~/.bashrc
grep -qxF "export PATH=\"$GEM_BIN:\$PATH\"" ~/.zshrc || echo "export PATH=\"$GEM_BIN:\$PATH\"" >> ~/.zshrc
export PATH="$GEM_BIN:$PATH"
wpscan --version
```

**OWASP ZAP (Zed Attack Proxy)**

```bash
wget -O "/tmp/zap.sh" "https://github.com/zaproxy/zaproxy/releases/download/v2.17.0/ZAP_2_17_0_unix.sh"
chmod +x /tmp/zap.sh
sudo /tmp/zap.sh
rm -f /tmp/zap.sh
```

**Included tools**

* `burpsuite` — Web application security testing and traffic interception.
* `cadaver` — WebDAV client for content manipulation.
* `dirb` — Web directory and content discovery.
* `dirsearch` — Web path brute-forcing.
* `ffuf` — Fast web fuzzer.
* `gobuster` — Directory/DNS/vhost busting.
* `httrack` — Website mirroring.
* `hurl` — HTTP request runner/testing.
* `nikto` — Web server security assessment.
* `sqlmap` — Automated SQL injection testing.
* `wafw00f` — WAF fingerprinting.
* `wapiti` — Web application vulnerability scanning.
* `websploit` — Web exploitation framework.
* `weevely` — PHP web shell generator/manager.
* `wfuzz` — Web application fuzzing and parameter testing.
* `whatweb` — Website technology fingerprinting.
* `wpscan` — WordPress vulnerability scanning.
* `zaproxy` — Automated web application security testing and traffic interception.

## 8.12 Install Wireless Tools

```bash
sudo apt -y install aircrack-ng blueman bluez bluez-hcidump btscanner bully cowpatty freeradius gnuradio gqrx-sdr gr-air-modes hackrf hcxtools inspectrum iw mdk3 mdk4 mfcuk mfoc miredo pixiewps reaver rtl-sdr ubertooth wavemon wifite
```

**Included tools**

* `aircrack-ng` — Wireless network security auditing suite.
* `blueman` — Bluetooth manager GUI.
* `bluez-hcidump` — Bluetooth HCI packet dumper.
* `bluez` — Bluetooth protocol stack.
* `btscanner` — Bluetooth device scanner.
* `bully` — Wireless WPS security auditing.
* `cowpatty` — WPA-PSK passphrase cracking.
* `freeradius` — RADIUS server for wireless auth testing.
* `gnuradio` — SDR signal processing framework.
* `gqrx-sdr` — SDR receiver GUI.
* `gr-air-modes` — ADS-B (aircraft) SDR decoding.
* `hackrf` — HackRF SDR tools.
* `hcxtools` — Wireless capture conversion and analysis utilities.
* `inspectrum` — Signal inspection for SDR captures.
* `iw` — Wireless device and configuration management.
* `mdk3` — 802.11 DoS/audit tool.
* `mdk4` — IEEE 802.11 wireless security testing.
* `mfcuk` — MIFARE Classic key recovery.
* `mfoc` — MIFARE Classic offline cracker.
* `miredo` — Teredo IPv6 tunneling.
* `pixiewps` — WPS PIN offline brute-force.
* `reaver` — WPS PIN attack tool.
* `rtl-sdr` — RTL-SDR driver/tools.
* `ubertooth` — Bluetooth sniffing hardware tools.
* `wavemon` — Wireless signal and connection monitoring.
* `wifite` — Automated wireless auditing.

## 8.13 Install Uncategorized Tools

This subsection collects general system, development, desktop, and non-security-specialized tools that do not fit a dedicated security category above.

```bash
sudo apt -y install 2ping afl++ android-sdk arduino can-utils chirp dhcpig firejail firewalk gnupg2 gradle hping3 ipv6toolkit irpas macchanger ncat rawtherapee siege slowhttptest socat spike swaks twinkle yersinia
```

**Included tools**

**Networking / System**

* `2ping` — Bi-directional ping utility.
* `afl++` — Advanced fuzzing framework.
* `android-sdk` — Android software development kit.
* `arduino` — Arduino IDE and tooling.
* `can-utils` — CAN bus utilities.
* `chirp` — Radio programming tool.
* `dhcpig` — DHCP exhaustion/starvation tool.
* `firejail` — Sandboxing tool.
* `firewalk` — Firewall rule mapping.
* `gnupg2` — GNU Privacy Guard.
* `gradle` — Build automation tool.
* `hping3` — Custom TCP/IP packet crafting.
* `ipv6toolkit` — IPv6 security assessment toolkit.
* `irpas` — Internet routing protocol attack suite.
* `macchanger` — Manipulating the MAC address of network interfaces.
* `ncat` — NMAP netcat reimplementation.
* `rawtherapee` — RAW photo editor.
* `siege` — HTTP load/stress testing.
* `slowhttptest` — Slow HTTP DoS testing.
* `socat` — Multipurpose relay.
* `spike` — Protocol fuzzing framework.
* `swaks` — SMTP testing Swiss Army knife.
* `twinkle` — SIP softphone.
* `yersinia` — Layer 2 protocol attack framework.

* * *

# 9. Install Additional Applications

Install additional applications to expand your Linux desktop environment with popular web browsers, privacy-focused tools, editors, office suites, email clients, and system utilities.

## 9.1 Install Google Chrome

Download the latest stable package, install it, and remove the installer:

```bash
wget -O "/tmp/google-chrome.deb" "https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb"
sudo apt -y install /tmp/google-chrome.deb
rm -f /tmp/google-chrome.deb
```

## 9.2 Install Opera

Download the latest stable package, install it, and remove the installer:

```bash
wget -O "/tmp/opera.deb" "https://download3.operacdn.com/ftp/pub/opera/desktop/140.0.6074.18/linux/opera-stable_140.0.6074.18_amd64.deb"
sudo apt -y install /tmp/opera.deb
rm -f /tmp/opera.deb
```

## 9.3 Install Brave

Download the official Brave repository signing key and repository configuration:

```bash
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
sudo curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources https://brave-browser-apt-release.s3.brave.com/brave-browser.sources
```

Update the APT package index and install Brave:

```bash
sudo apt -y update && sudo apt -y install brave-browser
```

## 9.4 Install Tor Browser

Download the official Tor Browser archive, extract it, and clean up `/tmp`:

```bash
wget -O "/tmp/tor-browser-linux-x86_64-16.0.3.tar.xz" "https://dist.torproject.org/torbrowser/16.0.3/tor-browser-linux-x86_64-16.0.3.tar.xz"
tar -xf /tmp/tor-browser-linux-x86_64-16.0.3.tar.xz -C /tmp
rm -f /tmp/tor-browser-linux-x86_64-16.0.3.tar.xz
```

Move the extracted Tor Browser files into your local share directory:

```bash
mkdir -p "$HOME/.local/share"
rm -rf "$HOME/.local/share/tor-browser"
mv /tmp/tor-browser "$HOME/.local/share/tor-browser"
```

Register Tor Browser in your desktop application menu:

```bash
$HOME/.local/share/tor-browser/start-tor-browser.desktop --register-app
```

## 9.5 Install Telegram Desktop

Download the archive, extract it cleanly, and move the application to your local share directory:

```bash
wget -O "/tmp/telegram.tar.xz" "https://telegram.org/dl/desktop/linux"
tar -xf /tmp/telegram.tar.xz -C /tmp
rm -f /tmp/telegram.tar.xz
mkdir -p "$HOME/.local/share"
rm -rf "$HOME/.local/share/telegram"
mv /tmp/Telegram "$HOME/.local/share/telegram"
```

Launch Telegram in the background (it will automatically create its desktop menu entry on first run):

```bash
nohup "$HOME/.local/share/telegram/Telegram" >/dev/null 2>&1 &
```

## 9.6 Install Sublime Text

Add the repository signing key and configuration:

```bash
wget -qO - "https://download.sublimetext.com/sublimehq-pub.gpg" | sudo tee /etc/apt/keyrings/sublimehq-pub.asc > /dev/null
echo -e 'Types: deb\nURIs: https://download.sublimetext.com/\nSuites: apt/stable/\nSigned-By: /etc/apt/keyrings/sublimehq-pub.asc' | sudo tee /etc/apt/sources.list.d/sublime-text.sources > /dev/null
```

Update APT and install Sublime Text:

```bash
sudo apt -y update && sudo apt -y install sublime-text
```

## 9.7 Install Visual Studio Code

Download the latest stable package, install it, and remove the installer:

```bash
wget -O "/tmp/visualcode.deb" "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64"
sudo apt -y install /tmp/visualcode.deb
rm -f /tmp/visualcode.deb
```

## 9.8 Install ProtonVPN

Download the repository package and verify its SHA-256 checksum **before** installing:

```bash
wget -O "/tmp/protonvpn-stable-release_1.0.10_all.deb" "https://repo.protonvpn.com/debian/dists/stable/main/binary-all/protonvpn-stable-release_1.0.10_all.deb"
echo "c8a9fffb4ebdd63db08ce7f11c9b0ac394064ae6a210feb9ab63a0f7d8d060a7 /tmp/protonvpn-stable-release_1.0.10_all.deb" | sha256sum --check -
```

Install the repository package, update APT, install the desktop client, and clean up `/tmp`:

```bash
sudo dpkg -i /tmp/protonvpn-stable-release_1.0.10_all.deb
sudo apt -y update && sudo apt -y install proton-vpn-gnome-desktop
rm -f /tmp/protonvpn-stable-release_1.0.10_all.deb
```

## 9.9 Install Proton Mail Bridge

Download the latest stable package, install it, and remove the installer:

```bash
wget -O "/tmp/protonmail-bridge_amd64.deb" "https://proton.me/download/bridge/protonmail-bridge_amd64.deb"
sudo apt -y install /tmp/protonmail-bridge_amd64.deb
rm -f /tmp/protonmail-bridge_amd64.deb
```

## 9.10 Install JetBrains Toolbox

Download the latest JetBrains Toolbox archive:

```bash
wget -O "/tmp/jetbrains-toolbox.tar.gz" "https://data.services.jetbrains.com/products/download?code=TBA&platform=linux"
```

Extract the archive into a temporary directory:

```bash
mkdir -p /tmp/jetbrains-toolbox-ext
tar -xzf /tmp/jetbrains-toolbox.tar.gz -C /tmp/jetbrains-toolbox-ext --strip-components=1
```

Create the destination directory and move the application files:

```bash
mkdir -p "$HOME/.local/share/JetBrains/Toolbox"
cp -r /tmp/jetbrains-toolbox-ext/* "$HOME/.local/share/JetBrains/Toolbox/"
```

Clean up temporary files:

```bash
rm -rf /tmp/jetbrains-toolbox.tar.gz /tmp/jetbrains-toolbox-ext
```

Launch JetBrains Toolbox in the background:

```bash
nohup "$HOME/.local/share/JetBrains/Toolbox/bin/jetbrains-toolbox" >/dev/null 2>&1 &
```

## 9.11 Install Rclone and Rclone Browser

Download and run the official Rclone installation script, then install Rclone Browser from APT and clean up `/tmp`:

```bash
wget -O "/tmp/rclone.sh" "https://rclone.org/install.sh"
chmod +x /tmp/rclone.sh && sudo /tmp/rclone.sh
rm -f /tmp/rclone.sh
sudo apt -y install rclone-browser
```

## 9.12 Install UbSploit Utilities

This step retrieves and installs `blitzclean`, `mediasane`, and `tubereaver` developed by NeosLab, resolving any missing dependencies automatically via `apt --fix-broken install` and cleaning up temporary `.deb` files afterward:

```bash
wget -O "/tmp/blitzclean_5.2.0_all.deb" "https://github.com/blitzsweep/app/releases/download/v5.2.0/blitzsweep_5.2.0_all.deb"
wget -O "/tmp/mediasane_1.2.6_all.deb" "https://github.com/mediasane/app/releases/download/v1.2.6/mediasane_1.2.6_all.deb"
wget -O "/tmp/tubereaver_1.4.4_all.deb" "https://github.com/tubereaver/app/releases/download/v1.4.4/tubereaver_1.4.4_all.deb"
sudo dpkg -i /tmp/blitzclean_5.2.0_all.deb /tmp/mediasane_1.2.6_all.deb /tmp/tubereaver_1.4.4_all.deb
sudo apt -y --fix-broken install
rm -f /tmp/blitzclean_5.2.0_all.deb /tmp/mediasane_1.2.6_all.deb /tmp/tubereaver_1.4.4_all.deb
```

## 9.13 Install LibreOffice

LibreOffice is a full-featured, open-source office productivity suite that includes Writer (word processing), Calc (spreadsheets), Impress (presentations), Draw (vector graphics), Base (databases), and Math (formula editing).

Install the complete LibreOffice suite and GNOME desktop integration via APT:

```bash
sudo apt -y update && sudo apt -y install libreoffice libreoffice-gnome
```

## 9.14 Install Evolution

Evolution is an integrated personal information management application that provides email, calendar, address book, task list, and memo features, with built-in support for Exchange Web Services (EWS) and Proton Mail Bridge.

Install Evolution along with the Exchange Web Services (EWS) plugin:

```bash
sudo apt -y install evolution evolution-ews
```

## 9.15 Install `syscare` System Maintenance Utility

This command downloads and installs the `syscare` maintenance script system-wide into `/usr/local/bin`, making it globally executable from any terminal session:

```bash
wget -qO- "https://raw.githubusercontent.com/neoslab/ubsploit/main/usr/local/bin/syscare" | sudo tee /usr/local/bin/syscare > /dev/null
sudo chmod +x /usr/local/bin/syscare
```

## 9.16 Install `dockwasher` System Maintenance Utility

This command downloads and installs the `dockwasher` maintenance script system-wide into `/usr/local/bin`, making it globally executable from any terminal session:

```bash
wget -qO- "https://raw.githubusercontent.com/neoslab/ubsploit/main/usr/local/bin/dockwasher" | sudo tee /usr/local/bin/dockwasher > /dev/null
sudo chmod +x /usr/local/bin/dockwasher
```

## 9.17 Install `vboxclean` System Maintenance Utility

This command downloads and installs the `vboxclean` maintenance script system-wide into `/usr/local/bin`, making it globally executable from any terminal session:

```bash
wget -qO- "https://raw.githubusercontent.com/neoslab/ubsploit/main/usr/local/bin/vboxclean" | sudo tee /usr/local/bin/vboxclean > /dev/null
sudo chmod +x /usr/local/bin/vboxclean
```

* * *

# 10. Post-Installation Finalization and Menu Cleanup

Run these final clean-up and organization steps to ensure your system is fully updated, removes any obsolete shortcuts, fixes ZAP's desktop entry and icon path, and organizes all applications nicely.

## 10.1 Final System Update, Upgrade, and Distribution Upgrade

```bash
sudo apt -y update && sudo apt -y upgrade && sudo apt -y dist-upgrade
```

## 10.2 Clean Unnecessary Packages and Cache

```bash
sudo apt -y autoremove --purge && sudo apt -y clean && sudo apt -y autoclean
```

## 10.3 Remove Unused Desktop Shortcuts

Delete the leftover Lynis security auditing desktop entry:

```bash
sudo rm -f /usr/share/applications/lstopo.desktop
sudo rm -f /usr/share/applications/lynis.desktop
sudo rm -f /usr/share/applications/texdoctk.desktop
```

## 10.4 Fix OWASP ZAP Desktop Entry

Move the auto-generated installation script desktop shortcut to the standard `zap.desktop` name, and append the custom icon path:

```bash
sudo mv /usr/share/applications/install4j_165jh5m-zap.sh.desktop /usr/share/applications/zap.desktop
echo "Icon=/opt/zaproxy/zap.ico" | sudo tee -a /usr/share/applications/zap.desktop > /dev/null
sudo chmod 644 /usr/share/applications/zap.desktop
```

## 10.5 Fix EDB Debugger Desktop Entry

Rename the display name of the auto-generated EDB debugger desktop shortcut from edb to EDB:

```bash
sudo sed -i 's/^Name=.*/Name=EDB/' /usr/share/applications/edb.desktop && sudo chmod 644 /usr/share/applications/edb.desktop && grep "^Name=" /usr/share/applications/edb.desktop

```

* * *

## Completion

**UbSploit setup complete!**

Your Ubuntu system is now transformed into a professional, developer-optimized workstation. You have full support for programming in multiple languages, secure communication tools, cloud synchronization, privacy protection, and a visually appealing terminal. From software development to cybersecurity analysis, this configuration ensures both flexibility and long-term stability for your daily workflow.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact

For any issues, suggestions, or questions regarding the project, please open a new issue on the official GitHub repository or reach out directly to the maintainer through the [GitHub Issues](issues) page for further assistance and follow-up.