# 一 Flask Ask app

useful links:
[Flask Ask Doc](https://media.readthedocs.org/pdf/flask-ask/latest/flask-ask.pdf)
# 二 Apache2 local server hosting

```
<VirtualHost *>
    ServerName localhost:5000

    WSGIDaemonProcess heater_control user=webdemo group=www-data threads=5
    WSGIScriptAlias / /home/webdemo/alexa/heater_control.wsgi

    <Directory /home/webdemo/alexa>
        WSGIProcessGroup heater_control
        WSGIApplicationGroup %{GLOBAL}
        #Order deny,allow
        #Allow from all
	Require all granted
    </Directory>
</VirtualHost>
```





# 三 Pagekite tunnel to a `https:` endpoint

[offical site](https://pagekite.net/)

# 四 Supervisor service keep the tunnel alive
Supervisor is a daemon tool to monitor and manage applications, [Offical site](http://supervisord.org/)
## Basic Use
Use `service supervisor stop` and `service supervisor start` start or end the service.

Configuration file is stored at `/etc/supervisor/conf.d/`**`YOURAPP`**`.conf`
```
[program:pagekite]
command=/home/webdemo/tunneling/pagekite.py
stdout_logfile=/home/webdemo/tunneling/out.log
stderr_logfile=/home/webdemo/tunneling/err.log
user=webdemo
environment=HOME="/home/webdemo",USER="webdemo"
```
`supervisorctl` is a command line interface to manage different applications

`systemctl status supervisor.service` to check the status of supervisor

# 五 AWS skill configuration 


 
