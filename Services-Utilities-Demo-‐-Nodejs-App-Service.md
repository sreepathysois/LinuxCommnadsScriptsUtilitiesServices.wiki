# 🚀 Install and Run Node.js as a systemd Service on Linux (Manual Setup)

This guide demonstrates how to:

- 📥 Download and install Node.js manually
- 📁 Move it to `/opt`
- 🧪 Create a simple app
- ⚙️ Configure a `systemd` service to run it on boot

---

## 🧰 Tools Used

- `curl` or `wget` – to download Node.js
- `tar` – to extract archive
- `mv`, `ln` – move and link binaries
- `systemctl` – create and manage service
- `tee` – to create files directly

---

## 📥 1. Download and Extract Node.js

```bash
wget https://nodejs.org/dist/v18.18.0/node-v18.18.0-linux-x64.tar.xz
# OR with curl
curl -O https://nodejs.org/dist/v18.18.0/node-v18.18.0-linux-x64.tar.xz

tar -xf node-v18.18.0-linux-x64.tar.xz
📁 2. Move Node.js to /opt

sudo mv node-v18.18.0-linux-x64 /opt/nodejs
🔗 3. Add Node and npm to PATH
bash
Copy
Edit
sudo ln -s /opt/nodejs/bin/node /usr/local/bin/node
sudo ln -s /opt/nodejs/bin/npm /usr/local/bin/npm
Test it:


node -v
npm -v
📝 4. Create a Simple Node.js App

sudo mkdir -p /srv/simpleapp
cd /srv/simpleapp
Create app.js:


sudo tee app.js > /dev/null <<EOF
const http = require('http');
const server = http.createServer((req, res) => {
  res.end('Hello from Node.js!');
});
server.listen(3000);
EOF
⚙️ 5. Create a systemd Service

sudo tee /etc/systemd/system/simpleapp.service > /dev/null <<EOF
[Unit]
Description=Simple Node.js App
After=network.target

[Service]
ExecStart=/opt/nodejs/bin/node /srv/simpleapp/app.js
Restart=always
User=nobody
Group=nogroup
Environment=PORT=3000

[Install]
WantedBy=multi-user.target
EOF

🚀 6. Start and Enable the Service

sudo systemctl daemon-reexec    # or daemon-reload
sudo systemctl start simpleapp
sudo systemctl enable simpleapp

Test the app:
curl http://localhost:3000
🧼 Optional: Clean Up
sudo systemctl stop simpleapp
sudo systemctl disable simpleapp
sudo rm /etc/systemd/system/simpleapp.service
sudo rm -rf /opt/nodejs /srv/simpleapp node-v18.18.0-linux-x64.tar.xz
✅ Recap
Step	Action
📦 Install Node	Manual install into /opt
⚙️ Configure	Expose via systemd
🧪 Verify	Use curl to test
🔄 Boot	Auto-start with system