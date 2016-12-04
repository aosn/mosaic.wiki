### /etc/systemd/system/mosaic.service

```
[Unit]
Description=AOSN Mosaic
After=syslog.target

[Service]
User=mosaic
ExecStart=/usr/bin/java -Dspring.profiles.active=production -jar /opt/mosaic/mosaic.war
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```