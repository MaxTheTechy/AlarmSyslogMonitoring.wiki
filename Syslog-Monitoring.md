Installation Steps:

First, stop your current manually running Python script if it's running.
Save the new UDP syslog monitor script:

```bash
sudo nano /your/path/udp_syslog_monitor.py
```

Make the script executable:
```bash
sudo chmod +x /your/path/udp_syslog_monitor.py
```
Create the new systemd service file:
```bash
sudo nano /etc/systemd/system/udp-syslog-monitor.service
```
Then paste 
```bash
[Unit]
Description=UDP Alarm System Syslog Monitor
After=network.target alarmsystem.service
Conflicts=syslog-monitor.service

[Service]
User=root
WorkingDirectory=/rsyslogapp
ExecStart=/usr/bin/python3 /your/path/udp_syslog_monitor.py
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal
SyslogIdentifier=udp-syslog-monitor

[Install]
WantedBy=multi-user.target
```



Reload systemd, enable and start the new service:
```bash

sudo systemctl daemon-reload
sudo systemctl enable udp-syslog-monitor.service
sudo systemctl start udp-syslog-monitor.service
```

Check the status:

```bash

sudo systemctl status udp-syslog-monitor.service
```


View the logs to confirm it's working:

```bash

sudo journalctl -u udp-syslog-monitor.service -f
```

And also check the log file:
```bash

sudo tail -f /var/log/alarmsys-monitor.log
``



How to test it:

You can send a test syslog message using the logger command:

```bash

logger "This is a test: NB: Sensor Disconnected for SENSOR123"
```

Or you can use netcat to send a UDP packet directly:

```bash

echo "NB: Sensor Disconnected for SENSOR123" | nc -u localhost 514
```


Check the logs to see if the message was received and processed.

Make sure that the UDP port 514 is only being used by one application at a time. If you have rsyslog or another syslog daemon also listening on this port, you'll need to either:

Configure it to forward messages to our script, or
Disable it and let our script handle everything.
