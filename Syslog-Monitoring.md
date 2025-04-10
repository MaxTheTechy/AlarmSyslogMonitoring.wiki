Installation Steps:

First, stop your current manually running Python script if it's running.
Save the new UDP syslog monitor script:
bashsudo nano /rsyslogapp/udp_syslog_monitor.py
Then paste the first artifact content.
Make the script executable:
bashsudo chmod +x /rsyslogapp/udp_syslog_monitor.py

Create the new systemd service file:
bashsudo nano /etc/systemd/system/udp-syslog-monitor.service
Then paste the second artifact content.
Stop the previous monitor if it's running:
bashsudo systemctl stop syslog-monitor.service
sudo systemctl disable syslog-monitor.service

Reload systemd, enable and start the new service:
bashsudo systemctl daemon-reload
sudo systemctl enable udp-syslog-monitor.service
sudo systemctl start udp-syslog-monitor.service

Check the status:
bashsudo systemctl status udp-syslog-monitor.service

View the logs to confirm it's working:
bashsudo journalctl -u udp-syslog-monitor.service -f
And also check the log file:
bashsudo tail -f /var/log/alarmsys-monitor.log


How to test it:

You can send a test syslog message using the logger command:
bashlogger "This is a test: NB: Sensor Disconnected for SENSOR123"

Or you can use netcat to send a UDP packet directly:
bashecho "NB: Sensor Disconnected for SENSOR123" | nc -u localhost 514

Check the logs to see if the message was received and processed.

Make sure that the UDP port 514 is only being used by one application at a time. If you have rsyslog or another syslog daemon also listening on this port, you'll need to either:

Configure it to forward messages to our script, or
Disable it and let our script handle everything.

If you continue to have issues, I can help troubleshoot further.Retry[Claude can make mistakes. Please double-check responses.](https://support.anthropic.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on) 3.7 Sonnet