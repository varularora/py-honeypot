# 🍯 Simple Multi-Service Honeypot

A lightweight Python honeypot that simulates **SSH, HTTP, and FTP** services to detect and log unauthorized access attempts. Built for security research, threat intelligence collection, and learning attacker behavior.

> ⚠️ **For educational and authorized use only.** Deploy only on systems you own or have explicit written permission to monitor. Unauthorized use may violate local laws including Singapore's **Computer Misuse Act (Cap. 50A)**.

---

## Features

- 🔐 **Fake SSH** — Captures SSH client banners and login attempts
- 🌐 **Fake HTTP** — Serves a decoy admin login page and logs all requests
- 📁 **Fake FTP** — Captures FTP credentials (username + password) before rejecting login
- 📋 **Structured JSON logging** — Every event logged with timestamp, source IP, port, and payload
- 📊 **Built-in report generator** — Summary of top attacker IPs and activity by service
- 🛑 **Graceful shutdown** — Ctrl+C cleanly stops all listeners and prints final report
- 🧵 **Multi-threaded** — Each connection handled in its own thread; all 3 services run concurrently

---

## Requirements

- Python 3.7+
- No external dependencies — standard library only

---

## Usage

### Start the honeypot
```bash
python3 honeypot.py
```

### Generate a report from captured events
```bash
python3 honeypot.py report
```

### Run on standard ports (requires root)
Edit `CONFIG` in the script to set ports to `22`, `80`, `21`, then:
```bash
sudo python3 honeypot.py
```

---

## Default Ports

| Service | Default Port | Notes                  |
|---------|-------------|------------------------|
| SSH     | 2222        | Change to 22 with sudo |
| HTTP    | 8080        | Change to 80 with sudo |
| FTP     | 2121        | Change to 21 with sudo |

---

## Sample Output

```
2024-01-15 08:23:11 [WARNING] [SSH]  Connection from 203.0.113.42:51234 | Data: SSH-2.0-PuTTY_Release_0.79
2024-01-15 08:23:45 [WARNING] [HTTP] Connection from 198.51.100.7:44892  | Data: GET /admin HTTP/1.1
2024-01-15 08:24:02 [WARNING] [FTP]  Connection from 203.0.113.42:51290  | Data: PASS s3cr3t123
```

### Report
```
==================================================
  HONEYPOT REPORT — 47 events captured
==================================================

[By Service]
  FTP        12 attempts
  HTTP       28 attempts
  SSH         7 attempts

[Top Attacker IPs]
  203.0.113.42         19 attempts
  198.51.100.7         15 attempts
  192.0.2.100           8 attempts
```

---

## Log Files

| File                    | Format | Contents                          |
|-------------------------|--------|-----------------------------------|
| `honeypot.log`          | Text   | Human-readable timestamped events |
| `honeypot_events.json`  | JSON   | Structured events for analysis    |

### JSON Event Schema
```json
{
  "timestamp": "2024-01-15T08:23:11Z",
  "service":   "FTP",
  "src_ip":    "203.0.113.42",
  "src_port":  51290,
  "data":      "PASS s3cr3t123",
  "credentials": {
    "username": "admin",
    "password": "s3cr3t123"
  }
}
```

---

## Configuration

Edit the `CONFIG` dictionary at the top of `honeypot.py`:

```python
CONFIG = {
    "ssh_port":  2222,   # Listening port for fake SSH
    "http_port": 8080,   # Listening port for fake HTTP
    "ftp_port":  2121,   # Listening port for fake FTP
    "log_file":  "honeypot.log",
    "json_log":  "honeypot_events.json",
    "max_conn":  5,      # Max simultaneous connections per service
    "timeout":   10,     # Socket timeout in seconds
}
```

---

## Background & Motivation

This project was built to complement hands-on SOC experience — specifically around **early threat detection, attacker behaviour analysis, and incident triage**. A honeypot is a valuable addition to any defence-in-depth strategy, providing:

- **Early warning** of reconnaissance and lateral movement attempts
- **Threat intelligence** on attacker tooling, credential spray patterns, and scan signatures
- **Zero false-positive alerts** — any connection to a honeypot port is inherently suspicious

The structured JSON output is designed to plug directly into SIEM pipelines (Graylog, Splunk, Elastic), consistent with real-world SOC workflows involving **Layer 3, Layer 4, and Layer 7 attack analysis**.

---

## Extending the Honeypot

Ideas for further development:
- Add a **Telnet** or **RDP** honeypot service
- Integrate with **GeoIP** to map attacker locations
- Send **email/Slack alerts** on new connection
- Forward JSON events to **Elasticsearch / Splunk / Graylog**
- Add a **Flask dashboard** for real-time monitoring
- Containerize with **Docker** for easy cloud deployment
- Correlate hits with **MITRE ATT&CK** TTPs for attacker classification

---

## Legal & Ethical Notice

This tool is intended strictly for:
- Authorized security monitoring on your own infrastructure
- Cybersecurity research and education
- CTF (Capture The Flag) environments

**Do not** deploy on networks you do not own. In Singapore, unauthorized interception of computer communications may violate the **Computer Misuse Act (Cap. 50A)**. Always obtain written authorization before deployment.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Author

**Varul Arora**
SOC Manager | Cybersecurity Professional | Singapore
MSc Applied Cyber Security — Queen's University Belfast
CEH | CompTIA PenTest+

📧 varularorasg@gmail.com · 📱 +65 8136 6262
🔗 [LinkedIn](#) · [GitHub](#)

> *6+ years of experience across SOC leadership, incident response, DDoS mitigation, WAF management, and threat intelligence — at Thales Imperva (Singapore), Imperva (UK), and Nihon Cyber Defence (Japan).*
