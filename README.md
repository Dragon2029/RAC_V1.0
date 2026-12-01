# RAC V1.0
### Remote Access Control

A Python-based remote access control project designed for authorized remote access, system monitoring, and device management in controlled environments.

---

## ✨ Features

- 📁 File transfer between authorized devices.
- 🖥️ Remote screen viewing with user consent.
- 👥 Support for multiple authorized client connections.
- 🌐 TCP-based communication.
- 🔄 Automatic connection recovery.
- 💻 Remote system administration capabilities.
- ⚙️ Configurable server IP address and port.
- 🔐 Secure and authenticated communication.

## 🛠️ Technologies Used

- Python 3

### Python Libraries

- `vidstream`
- `sounddevice`
- `pyautogui`
- `scipy`

## 📂 Project Structure

```text
RAC_V1.0/
│
├── Target/
│   ├── Builder.py
│   ├── hidden-import.txt
│   ├── icon.ico
│   └── target.py
│
├── requirements.txt
├── rmc.py
└── README.md
```

## 🚀 Getting Started

### Requirements

- Python 3
- Kali Linux or another Linux distribution
- An authorized Windows test environment

### Clone the Repository

```bash
git clone https://github.com/Dragon2029/RAC_V1.0.git

cd RAC_V1.0
```

### Set Up the Environment

```bash
python3 -m venv .env

source .env/bin/activate

pip install -r requirements.txt
```

## 🔒 Security & Authorization

This project is intended exclusively for authorized administration, educational purposes, and controlled laboratory environments.

- Obtain explicit permission before connecting to any device.
- Use authentication to protect remote sessions.
- Protect network communications.
- Maintain logs of administrative activities.
- Never use the software to access devices without authorization.

## 👤 Developer

**Eng. Fouad Mohamed**

GitHub: [@Dragon2029](https://github.com/Dragon2029)

Repository: [RAC V1.0](https://github.com/Dragon2029/RAC_V1.0)

---

<p align="center">
  <b>RAC V1.0</b><br>
  Remote Administration & Control
</p>
