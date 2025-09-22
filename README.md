[safe_hotkey_demo.py](https://github.com/user-attachments/files/22457599/safe_hotkey_demo.py)
---

# Keylogger Defensive Lab 🛡️

## 📌 Objective

Understand how attackers capture keystrokes and **learn defensive monitoring techniques**.
⚠️ This project is **strictly educational**. No malicious keylogging is implemented here. Instead, we build a **benign hotkey demo** and defensive detection scripts to simulate analysis in a safe environment.

---

## 🖥️ Environment Setup

* **Host**: Kali Linux VM (tested on Python 3.10+)
* **Tools Used**:

  * Python (`pynput`, `psutil`)
  * `auditd` / `ausearch`
  * `inotify`
  * `tcpdump` / Wireshark

---
```

---

## 🚀 Usage

### 1. Install Dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pynput psutil
```

### 2. Run Safe Hotkey Demo

```bash
python safe_hotkey_demo.py
```

* Press **Ctrl+Shift+H** → prints a message (benign).
* Press **Esc** → exit.

---

### 3. Run Detection Script

```bash
python linux_detect.py
```

* Scans for suspicious startup entries, crontabs, executables in `/tmp`, `~/.local/bin`, etc.
* Produces `linux_detect_report.json`.

---

## 📑 Sample Outputs
<img width="1504" height="608" alt="demo_running (1)" src="https://github.com/user-attachments/assets/b69b3264-68e7-4438-9dc0-2c5c8eddb6fe" />
<img width="5138" height="784" alt="ausearch_output (1)" src="https://github.com/user-attachments/assets/5fef1e1b-8fcb-4841-a897-a3c794a2bd00" />
<img width="3111" height="1136" alt="linux_detect_report_snippet" src="https://github.com/user-attachments/assets/3ac8f07c-f748-473a-a076-ac6fad5d1405" />

---



---

## ⚠️ Disclaimer

This repository is for **educational purposes only**.
Do **not** use keylogging techniques on systems you don’t own or without permission.

---

