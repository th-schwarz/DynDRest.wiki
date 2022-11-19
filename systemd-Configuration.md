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
     Active: active (running) since Wed 2022-11-16 13:39:16 CET; 2 days ago
   Main PID: 116019 (dyndrest.jar)
      Tasks: 44 (limit: 65000)
     Memory: 279.8M
     CGroup: /system.slice/dyndrest.service
             ├─116019 /bin/bash /opt/dyndrest/dyndrest.jar --logging.config=/opt/dyndrest/logback.xml
             └─116050 /usr/bin/java -Dsun.misc.URLClassPath.disableJarChecking=true -jar /opt/dyndrest/dyndrest-0.1.jar --logging.config=/opt/dyndrest/logback.xml

Nov 16 13:39:16 myhost.com systemd[1]: Started DynDRest - A simple REST-service for dynamic DNS..
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]:   ____              ____  ____           _
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]:  |  _ \ _   _ _ __ |  _ \|  _ \ ___  ___| |_
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]:  | | | | | | | '_ \| | | | |_) / _ \/ __| __|
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]:  | |_| | |_| | | | | |_| |  _ <  __/\__ \ |_
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]:  |____/ \__, |_| |_|____/|_| \_\___||___/\__|
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]:         |___/
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]: Version: 0.1
Nov 16 13:39:18 myhost.com dyndrest.jar[116050]: :: Spring Boot (v2.7.5) ::
```