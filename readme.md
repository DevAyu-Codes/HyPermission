# 🏳️ HyPermission Tool
This tool is written completely in python and it can help you get permission to unlock bootloader for HyperOS.

---
## 💻 Cloning the repo
```bash
cd ~/Downloads
git clone https://github.com/devayu-codes/hypermission MiTool
```
---

## ✏️ Modifying the script
```bash
cd MiTool
nano MiCommunityTool.py
```
Update `TG_BOT_TOKEN = "PASTE_YOUR_BOT_TOKEN_HERE"` and `TG_CHAT_ID = "PASTE_YOUR_CHAT_ID_HERE"` with your bot token and userid, get them from `@BotFather` and `@useridinfobotbot` and save with `CTRL+X`.

---
## 👾 Loging in to the tool
Make sure that your account has recovery email added as it is required to verify the login with otp.
```bash
python3 MiCommunityTool.py
```
---
## 🌇 Autostart on system reboot
```bash
mkdir -p ~/.config/systemd/user/
nano ~/.config/systemd/user/mi_auto.service
```
Paste this code and put your linux username where `USERNAME` is mentioned:
```ini
[Unit]
Description=Xiaomi Auto Permission Applier
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/USERNAME/Downloads/MiTool/
ExecStart=/usr/bin/python3 /home/USERNAME/Downloads/MiTool/MiCommunityTool.py
Restart=on-failure
RestartSec=60

[Install]
WantedBy=default.target
```
Save with `CTRL+X`
```bash
systemctl --user daemon-reload
systemctl --user enable --now mi_auto.service
sudo reboot
```
---
## ✨ Results
![Result](screenshot/image.png)
As you can see I didn't get the permission the first day but i surely did the 2nd, the bot will update you everyday about the result at `00:00 Beiging time`.