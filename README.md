# 🛡️ UFW SniffCat Reporter
[![Version](https://img.shields.io/github/package-json/v/SniffCatDB/UFW-SniffCat-Reporter?label=version)](https://github.com/SniffCatDB/UFW-SniffCat-Reporter)
[![License: GPL v3](https://img.shields.io/github/license/SniffCatDB/UFW-SniffCat-Reporter)](https://www.gnu.org/licenses/gpl-3.0)
[![Node.js](https://img.shields.io/badge/node-%3E%3D22.13.0-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![Last Commit](https://img.shields.io/github/last-commit/SniffCatDB/UFW-SniffCat-Reporter?label=last%20commit)](https://github.com/SniffCatDB/UFW-SniffCat-Reporter/commits)
[![Stars](https://img.shields.io/github/stars/SniffCatDB/UFW-SniffCat-Reporter)](https://github.com/SniffCatDB/UFW-SniffCat-Reporter/stargazers)

An integration tool designed to analyze UFW logs and report IP addresses blocked by the firewall to the [SniffCat](https://sniffcat.com) database.  
To prevent excessive reporting of the same IP address within a short time period, the tool uses a temporary cache file to track previously reported IP addresses.

⭐ If you like this repository or find it useful, I'd greatly appreciate it if you could give it a star. Many thanks!  
Also, check this out: [SniffCatDB/Cloudflare-WAF-To-SniffCat](https://github.com/SniffCatDB/Cloudflare-WAF-To-SniffCat)

> [!IMPORTANT]
> - If you'd like to make changes to any files in this repository, please start by creating a [public fork](https://github.com/SniffCatDB/UFW-SniffCat-Reporter/fork).
> - UDP traffic should not be reported!


## 📋 Requirements
- [Node.js + npm](https://gist.github.com/sefinek/fb50041a5f456321d58104bbf3f6e649)
- [PM2](https://www.npmjs.com/package/pm2) (`npm i -g pm2`)
- [Git](https://gist.github.com/sefinek/1de50073ffbbae82fc901506304f0ada)
- Linux (Ubuntu or Debian)


## ✅ Features
1. **Easy Configuration** – The [`config.js`](config.default.js) file allows for quick and simple configuration.
2. **Simple Installer** – Enables fast and seamless integration deployment.
3. **Self-IP Protection (IPv4 & IPv6)** – The script will never report IP addresses belonging to you or your server, even if you're using a dynamic IP address.
4. **IP Filtering** – Local and special-purpose IP addresses will never be reported.
5. **IP Whitelist** – Maintain a `whitelist.txt` file with IP addresses that should never be reported (e.g., your home IP when running on a VPS). The file is watched for changes and reloaded automatically.
6. **UDP Traffic Filtering** – UDP traffic is automatically skipped.
7. **Report Cooldown** – Prevents duplicate reports of the same IP within a configurable time window.
8. **Rate Limit Handling** – If the daily report limit is reached, reporting is paused until the limit resets.
9. **Discord Webhooks Integration**:
    - Critical notifications
    - Script error alerts
    - Daily summaries of reported IPs
10. **Update Notifications** – The script periodically checks for new versions and notifies you (also via Discord) when an update is available.


## 📥 Installation (Ubuntu & Debian)

### Automatic (easy & fast & recommended)
#### Via curl
```bash
bash <(curl -fsS https://raw.githubusercontent.com/SniffCatDB/UFW-SniffCat-Reporter/main/install.sh)
```

#### Via wget
```bash
bash <(wget -qO- https://raw.githubusercontent.com/SniffCatDB/UFW-SniffCat-Reporter/main/install.sh)
```

### Manually
#### Node.js installation
See: https://gist.github.com/sefinek/fb50041a5f456321d58104bbf3f6e649

#### Git installation
See: https://gist.github.com/sefinek/1de50073ffbbae82fc901506304f0ada

#### Commands
```bash
sudo apt update && sudo apt upgrade
cd ~
git clone --recurse-submodules https://github.com/SniffCatDB/UFW-SniffCat-Reporter.git ufw-sniffcat
cd ufw-sniffcat
npm install --omit=dev
cp config.default.js config.js
```

Open `config.js` and set `SNIFFCAT_API_KEY` ([get your API key](https://sniffcat.com/api)). Then run the commands below. If your UFW log is not in `/var/log/ufw.log`, change the path here and in `UFW_LOG_FILE`.
```bash
sudo chown syslog:"$USER" /var/log/ufw.log
sudo chmod 640 /var/log/ufw.log
npm install -g pm2@latest
sudo mkdir -p /var/log/ufw-sniffcat
sudo chown -R "$USER":"$USER" /var/log/ufw-sniffcat
pm2 start
eval "$(pm2 startup | grep sudo)"
pm2 save
```


## 🖥️ Usage
After a successful installation, the script will run continuously in the background, monitoring UFW logs and automatically reporting IP addresses.

Servers are constantly scanned by bots, usually looking for security vulnerabilities and similar weaknesses.
So don't be surprised if the number of reports sent to SniffCat exceeds a thousand the next day.

### 🔍 Check logs
```bash
pm2 logs ufw-sniffcat
```

### 🔄 Update
Run this in the project directory. It downloads the latest version, installs dependencies and restarts the PM2 process. Your `config.js` stays unchanged.
```bash
npm run update
```

### 📄 Example reports
```text
Blocked by UFW on homeserver1 [80/tcp]
Source port: 23639
TTL: 247
Packet length: 40
TOS: 0x00

This report was generated by:
https://github.com/SniffCatDB/UFW-SniffCat-Reporter
```

```text
Blocked by UFW on homeserver1 [30049/tcp]. Generated by: https://github.com/SniffCatDB/UFW-SniffCat-Reporter
```


## 🤝 Development
If you want to contribute to the development of this project, feel free to create a new [Pull request](https://github.com/SniffCatDB/UFW-SniffCat-Reporter/pulls). I will definitely appreciate it!


## 🔑 [GPL-3.0 License](LICENSE)
Copyright © 2025-2026 [Sefinek](https://sefinek.net)