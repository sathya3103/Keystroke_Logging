# Keystroke Logging Demonstration (Cross-Platform)

## 📘 Overview
This project is a **cross-platform keystroke logging demonstration** developed using Python for **educational and defensive cybersecurity purposes**.  

It shows how keystrokes can be captured in a controlled lab environment to understand malware behavior and improve endpoint security.

The program logs keystrokes in:
- ✅ Clean readable format
- ⏱ Timestamp-based forensic format

Supported on:
- Windows
- Linux (including Kali Linux)

---

## 🎯 Objectives
- Understand how keyloggers capture keyboard events.
- Demonstrate logging mechanisms used in malware.
- Study defensive awareness and detection techniques.
- Build a safe cybersecurity lab demo.

---

## 🛠️ Technologies Used
- **Python 3**
- **pynput** library
- Python **virtual environment (venv)**
- VMware Workstation / VirtualBox (for lab testing)
- OS: Windows, Linux (Kali)


---

## ⚙️ Setup Instructions

### 🔹 1. Clone the Repository
```
git clone https://github.com/sathya3103/Keystroke_Logging.git\

cd Keystroke_Logging
```

---

### 🔹 2. Create Virtual Environment

**Windows:**
```
python -m venv venv

venv\Scripts\activate

```
**Linux:**
```
python3 -m venv venv

source venv/bin/activate
```

---

### 🔹 3. Install Dependencies
```
pip install pynput
```
---

### 🔹 4. Run the Program
```
python main.py
```


The keylogger will start running.

➡ Press **ESC** to stop safely.

---

## 📑 Output Files

After execution, logs will be generated as:

- `clean_log.txt` → Clean readable keystrokes  
- `timestamp_log.txt` → Keystrokes with date & time

Example:


hi i'm a developer


**Timestamp log**

2025-12-10 14:05:30 - 'h'

2025-12-10 14:05:31 - 'i'


---

## 🔐 Security & Ethical Notice

⚠️ This project is strictly for:
- Cybersecurity education
- Malware behavior analysis
- Defensive research

❌ Do NOT use this software:
- On systems you do not own
- Without explicit permission
- For spying or illegal activities

Unauthorized use of keyloggers is unethical and illegal.

---

## 🧠 Defensive Measures (Awareness)
To protect systems from keyloggers:
- Use updated antivirus/EDR
- Monitor running processes
- Avoid unknown scripts/software
- Restrict execution permissions
- Run suspicious code only in sandboxes or VMs

---

## 📸 Screenshots
Screenshots of:

- Running program
- Generated logs  
are available in the `screenshots/` folder.

---

## 👤 Author
**Sathyanesar**  
B.E. Computer Science Engineering Student  
GitHub: https://github.com/sathya3103

---

## 📜 License
This project is released for **educational use only**.
