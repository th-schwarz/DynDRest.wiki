# Example

```
[Unit]
Description=DynDRest - A simple REST-service for dynamic DNS.
After=network.target

[Service]
User=dyndrest
Group=adm
ExecStart=/opt/dyndrest/dyndrest.jar --logging.config=/opt/dyndrest/logback.xml
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

Imporant: Don't forget to customize user, group, the path to the jar file and to the logback configuration file!

# status output

```
● dyndrest.service - DynDRest - A simple REST-service for dynamic DNS.
     Loaded: loaded (/etc/systemd/system/dyndrest.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2022-12-11 12:43:06 CET; 2 weeks 1 days ago
   Main PID: 670 (dyndrest.jar)
      Tasks: 46 (limit: 65000)
     Memory: 165.1M
     CGroup: /system.slice/dyndrest.service
             ├─670 /bin/bash /opt/dyndrest/dyndrest.jar --logging.config=/opt/dyndrest/logback.xml
             └─839 /usr/bin/java -Dsun.misc.URLClassPath.disableJarChecking=true -jar /opt/dyndrest/dyndrest-0.1-SNAPSHOT.jar --logging.config=/opt/dyndrest/log>

Dec 11 12:43:06 mail.mein-email-fach.de systemd[1]: Started DynDRest - A simple REST-service for dynamic DNS..
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]:   ____              ____  ____           _
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]:  |  _ \ _   _ _ __ |  _ \|  _ \ ___  ___| |_
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]:  | | | | | | | '_ \| | | | |_) / _ \/ __| __|
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]:  | |_| | |_| | | | | |_| |  _ <  __/\__ \ |_
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]:  |____/ \__, |_| |_|____/|_| \_\___||___/\__|
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]:         |___/
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]: Version: 0.1-SNAPSHOT
Dec 11 12:43:09 mail.mein-email-fach.de dyndrest.jar[839]: :: Spring Boot (v2.7.5) ::
```