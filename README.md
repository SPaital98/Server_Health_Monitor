🚀 Server Health Monitoring Script

A beginner-friendly DevOps project that monitors server health using a Bash script.

This project tracks:

✅ CPU Usage

✅ Memory Usage

✅ Disk Usage

✅ Running Docker Containers (Optional)

✅ Logs output to a file

✅ Generates warnings if thresholds exceed

🎯 Project Overview

This script helps monitor basic server performance metrics and logs them into a file for tracking and debugging purposes.

It is useful for:

DevOps beginners

Linux practice

Interview demonstrations

GitHub portfolio projects

📁 Project Structure
server-health-monitor/
│
├── monitor.sh
├── README.md
└── logs/
    └── health.log
🛠 Step 1: Create Project Structure
mkdir server-health-monitor
cd server-health-monitor
touch monitor.sh README.md
mkdir logs
ls
✍ Step 2: Add the Monitoring Script

Open the file:

nano monitor.sh

Paste your complete monitoring script inside and save.

🔐 Step 3: Give Execute Permission
chmod +x monitor.sh
▶ Step 4: Run the Script
./monitor.sh

Check the log output:

cat logs/health.log
📝 Sample Output
Server Health Check at 2026-02-25 12:00:00
CPU Usage: 15%
Memory Usage: 42%
Disk Usage: 38%
Running Docker Containers: 1
Health check completed.

If usage exceeds threshold, it will log:

WARNING: High CPU Usage!
WARNING: High Memory Usage!
WARNING: High Disk Usage!
⚙ Threshold Configuration

Inside monitor.sh you can modify:

CPU_THRESHOLD=70
MEM_THRESHOLD=70
DISK_THRESHOLD=80

Adjust according to your requirement.

⏰ Step 5: Automate Using Cron

Open crontab:

crontab -e

Add this line:

*/2 * * * * /home/ec2-user/server-health-monitor/monitor.sh

This runs the script every 2 minutes.

To verify cron logs:

cat logs/health.log

![Alt text for the image](https://github.com/SPaital98/Server_Health_Monitor/blob/79ee6e58f7972d3cb8e0fc64d087ad22c1a32512/Health_Monitor.PNG)
