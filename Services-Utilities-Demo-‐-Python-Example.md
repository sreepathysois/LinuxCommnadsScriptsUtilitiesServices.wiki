# 🧪 Linux Data Science Task – Python Script as a systemd Service

This walkthrough shows how to:
- 📥 Download a dataset using `curl`
- 🐍 Analyze it with Python (`pandas`)
- 🗃 Save the summary
- ⚙️ Run the script via `systemd` as a background service

---

## 📦 1. Create a Working Directory

```bash
mkdir -p ~/weather-app
cd ~/weather-app
🌐 2. Download Dataset using curl
We'll use a public CSV dataset (heights and weights):

curl -o weather.csv https://people.sc.fsu.edu/~jburkardt/data/csv/hw_200.csv
Check contents:


head weather.csv
🐍 3. Write the Python Analysis Script
Create the Python file:


nano analyze.py
Paste the following:

python
Copy
Edit
import pandas as pd

df = pd.read_csv("weather.csv")
summary = df.describe()
summary.to_csv("summary.csv")
print("Summary generated at summary.csv")
Install pandas if not available:


pip3 install pandas
Run and test:


python3 analyze.py
cat summary.csv
📁 4. Move Files to Shared Location

sudo mkdir -p /srv/weather-app
sudo cp analyze.py weather.csv /srv/weather-app/
sudo chown -R root:root /srv/weather-app
⚙️ 5. Create a systemd Service

sudo tee /etc/systemd/system/weather-analyze.service > /dev/null <<EOF
[Unit]
Description=Weather Analyzer Script
After=network.target

[Service]
ExecStart=/usr/bin/python3 /srv/weather-app/analyze.py
WorkingDirectory=/srv/weather-app
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
🚀 6. Start and Enable the Service

sudo systemctl daemon-reload
sudo systemctl start weather-analyze
Check logs:


journalctl -u weather-analyze --no-pager
Verify output:


cat /srv/weather-app/summary.csv
Enable on boot:


sudo systemctl enable weather-analyze
🧼 Optional: Clean Up

sudo systemctl stop weather-analyze
sudo systemctl disable weather-analyze
sudo rm /etc/systemd/system/weather-analyze.service
sudo rm -rf /srv/weather-app ~/weather-app 



<html>
<body>
<!--StartFragment--><h2 data-start="2239" data-end="2249">✅ Recap</h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Step | Action
-- | --
📥 Download CSV | With curl
🐍 Analyze with Python | Using pandas
⚙️ Schedule execution | As a systemd service
🗃 Output stored | In summary.csv
🔄 Auto-run on boot | With enable

</div></div><!--EndFragment-->
</body>
</html>