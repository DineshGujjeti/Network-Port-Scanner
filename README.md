# Network Port Scanner (GUI-Based) 🛡️

![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Internship](https://img.shields.io/badge/Internship-AICTE%20VOIS%20Edunet-orange)

A high-performance, multi-threaded TCP port scanner featuring a clean Graphical User Interface. This tool allows security enthusiasts and administrators to identify open ports and active services on a target host efficiently.

## 📌 Project Overview
This project was developed during the **AICTE VOIS Edunet Cyber Security Internship**. It serves as a practical implementation of network security scanning, focusing on:
- **Socket Programming:** Utilizing the `socket` module for TCP handshakes.
- **Concurrency:** Managing up to 500 simultaneous threads for rapid scanning.
- **UI/UX:** Providing a real-time progress tracking and results management system via Tkinter.

---

## ✨ Key Features
* **Fast Scanning:** Multi-threaded architecture significantly reduces scan time.
* **Service Detection:** Automatic mapping of common ports (SSH, HTTP, MySQL, etc.).
* **Real-Time Feedback:** Includes a progress bar, elapsed timer, and live result logging.
* **Safe Execution:** Ability to stop/abort an active scan at any time.
* **Report Generation:** Save discovery results directly to a `.txt` file for documentation.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.7 or higher
- Tkinter (standard with most Python installs)

### Installation
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/DineshGujjeti/Network-Port-Scanner.git](https://github.com/DineshGujjeti/Network-Port-Scanner.git)
   cd nmap_portscan_gui
    ```
2. **Run the application:**
```bash
  python portscanergui.py
 ```
3. **Perform a Scan:**
- Enter the Target IP (e.g., 127.0.0.1 or scanme.nmap.org).
- Define the Port Range (e.g., 1 to 1024).
- Click Start Scan.
- Scan: Click Start Scan to begin. Results will populate the "Open Ports" window in real-time.
- Save: Once finished, click Save Results to export the findings to a text file.

## 📊 Common Services Detected

The scanner is pre-configured to recognize and label the following standard network services:

| Port | Service | Port | Service |
| :--- | :--- | :--- | :--- |
| **21** | FTP (File Transfer) | **143** | IMAP (Email) |
| **22** | SSH (Secure Shell) | **443** | HTTPS (Secure Web) |
| **23** | Telnet | **3306** | MySQL (Database) |
| **25** | SMTP (Email) | **3389** | RDP (Remote Desktop) |
| **53** | DNS (Domain Name) | **5900** | VNC (Remote Access) |
| **80** | HTTP (Web) | **8080** | HTTP-Alt (Proxy) |
| **110** | POP3 (Email) | **Other** | Reported as "Unknown" |

---
