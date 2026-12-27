# NetHunter Rootless Installer

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:00C9FF&height=220&section=header&text=Nethunter%20Rootless%20Installer&fontSize=55&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Turn%20Your%20Android%20Phone%20Into%20A%20Portable%20Penetration%20Testing%20Lab&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.4.0-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-98.2K-0F2027?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-android%20%7C%20no%20root-3DDC84?style=flat-square&logo=android&logoColor=white)

</div>

---

## 📱 The Ultimate Pocket Hacking Tool

Kali NetHunter is the most powerful mobile penetration testing platform in the world. But traditionally, it required a rooted Android device to install. For the vast majority of users, rooting is too complex, too risky, and voids the warranty.

**NetHunter Rootless Installer** is the solution. This is a powerful, open-source script that installs the entire Kali NetHunter environment on your phone **without requiring root access**.

This repository provides a complete, one-click installation process. It downloads the official Kali ARM64 rootfs, sets it up in a proot environment (just like Termux), and installs the full suite of penetration testing tools. It includes a beautiful desktop environment (XFCE) that you can access via VNC. It is the ultimate tool for ethical hackers who want a portable lab.

<img width="640" height="480" alt="sddefault (27)" src="https://github.com/user-attachments/assets/2c3714f3-ffda-4459-92b2-b1a33a854bd3" />


---

## 🏗️ The Three Layers Of The Installer

We have structured the installer to be fast, secure, and easy to use.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The RootFS** | The Kali Linux filesystem | ARM64, Tarball |
| **The Proot** | The sandboxed environment | Proot, Termux |
| **The GUI** | The XFCE desktop via VNC | VNC Server, XFCE4 |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **No Root Required** | Install NetHunter on any Android device |
| **Full Kali Linux** | Access to all Kali tools (Metasploit, Nmap, etc.) |
| **Graphical Desktop** | Access the XFCE desktop via VNC |
| **One-Click Setup** | Automate the entire installation process |
| **Lightweight** | Runs smoothly on mid-range phones |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to turn your phone into a lab?

[![Get Installer](https://img.shields.io/badge/📱_GET_INSTALLER-0F2027?style=for-the-badge&logoColor=white)](https://share.google/kr6O0BheeorH2V0rE)

</div>

---

## ⚙️ Quick Setup

You will need an Android device running Android 10+ and the Termux app installed.

```bash
# Step 1: Install Termux from F-Droid
# Step 2: Open Termux and update packages
pkg update && pkg upgrade

# Step 3: Install the required dependencies
pkg install wget tar proot-distro

# Step 4: Download and run the installer
wget https://raw.githubusercontent.com/your-username/nethunter-rootless-installer/master/install.sh
chmod +x install.sh
./install.sh
```

Once the installation finishes, type `start-desktop` to launch the XFCE desktop. Connect to it using a VNC client at `localhost:5901`.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/kr6O0BheeorH2V0rE)

</div>

---

## 🧠 Under The Hood: How Rootless Works

How can a Linux distribution run on Android without root? The answer is **PRoot**.

PRoot is a user-space implementation of `chroot`. It creates a virtual root filesystem (`/data/data/com.termux/files/usr/var/lib/proot-distro/`). All system calls are intercepted and remapped to this fake root.

This means you can install any Linux distribution, and it will think it has root access within its sandbox, while the underlying Android system remains completely untouched and secure.

---

## 🛠️ Tech Stack

<div align="center">

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Termux](https://img.shields.io/badge/Termux-000000?style=flat-square&logo=gnometerminal&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>


---

## 🤝 Community & Contributing

We believe that security tools should be accessible to everyone. If you have found a bug in the installer, improved the performance, or want to add support for a new device, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your setups, ask for help with Termux, and discuss the latest trends in mobile security.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@nethunter-rootless.dev.

---

<div align="center">

### ⭐ If this installer powers your mobile lab, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/nethunter-rootless-installer)

---

### 🚀 Start hacking today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/kr6O0BheeorH2V0rE)

<sub>Crafted with precision and ❤️ by the NetHunter Rootless Installer community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:0F2027&height=120&section=footer)

</div>