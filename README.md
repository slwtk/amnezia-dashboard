# 🚀 Amnezia Dashboard

<p align="center">
  <b>Real-time CLI dashboard for WireGuard clients in Amnezia VPN</b><br>
  Clean • Fast • Zero-dependency (almost)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/bash-4.0%2B-blue">
  <img src="https://img.shields.io/badge/docker-required-blue">
  <img src="https://img.shields.io/badge/jq-required-green">
  <img src="https://img.shields.io/badge/license-MIT-lightgrey">
</p>

---

## ✨ Features

- 🔍 Real-time VPN client monitoring  
- 🧠 Human-readable handshake (`1m 3s`, `2h 10m`)  
- 📊 Traffic usage (RX / TX / TOTAL)  
- 🎯 Smart status indicators  
  - 🟢 active (< 1 min)  
  - 🟡 idle (< 5 min)  
  - 🔴 offline  
- 📦 Native support for **Amnezia VPN (Docker)**  
- ⚡ Fast, lightweight, no external services  

---

## 📸 Example Output

```
🟢 vlad_phone    (178.204.106.40:61645) [3s]
🟡 timur_phone   (188.225.48.229:1555)  [1m 1s]
🔴 maria_phone   (178.204.106.40:50301) [3h 37m]
```

---

## 🚀 Usage

### Full dashboard
```bash
amnezia-dashboard
```

### Clients only
```bash
amnezia-dashboard clients
```

### Traffic stats
```bash
amnezia-dashboard usage
```

### Live mode (auto-refresh)
```bash
amnezia-dashboard watch
```

### Help
```bash
amnezia-dashboard --help
```

---

## ⚙️ Installation

```bash
git clone https://github.com/<your-username>/amnezia-dashboard.git
cd amnezia-dashboard

sudo cp amnezia-dashboard /usr/local/bin/amnezia-dashboard
sudo chmod +x /usr/local/bin/amnezia-dashboard
```

---

## 🔧 Requirements

- Docker
- jq
- WireGuard (`wg` inside container)

---

## ⚙️ Configuration

### Default container
```
amnezia-awg2
```

### Override container
```bash
VPN_CONTAINER=my-container amnezia-dashboard
```

### Threshold tuning

```bash
GREEN_THRESHOLD=60
YELLOW_THRESHOLD=300
```

---

## 🧠 How it works

- Reads clients from:
  ```
  /opt/amnezia/awg/clientsTable
  ```
- Parses live state from:
  ```
  wg show
  ```
- Merges:
  - client names  
  - handshake time  
  - traffic stats  

---

## 🧩 Philosophy

This tool is designed to be:

- 🪶 Minimal (pure bash)
- 🔍 Transparent (no magic)
- ⚙️ Hackable (easy to extend)

---

## 🛠️ Roadmap (maybe)

- [ ] XRay support
- [ ] JSON output mode
- [ ] Prometheus exporter
- [ ] systemd integration

---

## 📄 License

MIT

---

## ⭐ Support

If this saved you time — drop a ⭐ on the repo
