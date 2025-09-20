# Linux Web Hosting with Backup & Monitoring

This project demonstrates hosting a static web page using Python's HTTP server,  
with automated backup and server monitoring using shell scripts and cron jobs.

## Features
- Lightweight Python HTTP server (no root privileges required)
- Daily automated backup with timestamped archives
- Monitoring script to restart the server automatically if it stops
- Cron jobs for automation
- Logging for both backup and server restart

## Project Files
- `index.html` → Sample static web page
- `backup_web.sh` → Script for automated backups
- `check_server.sh` → Script for server monitoring and automatic restart
- `README.md` → Project documentation

## Setup & How to Run

### 1. Navigate to the Project Directory
```
cd ~/my_web_project
```
### 2.Make Scripts Executable
```
chmod +x backup_web.sh
chmod +x check_server.sh
```

### 3. Start the Python Web Server
```
python3 -m http.server 8080
```

### 4. Run Backup Script Manually
```
./backup_web.sh
```
Creates a timestamped backup in ~/my_web_project_backup/

Logs backup activity in backup_log.txt

### 5. Run Server Monitoring Script Manually
```
./check_server.sh
```
Checks if the server is running

Restarts it automatically if it has stopped

Logs restart activity in server_log.txt

### 6. Automate with Cron
Backup script daily at 2am:
```
0 2 * * * /home/deeksha/my_web_project/backup_web.sh
```
Server Monitor every 5 minutes:
```
*/5 * * * * /home/deeksha/my_web_project/check_server.sh
```
