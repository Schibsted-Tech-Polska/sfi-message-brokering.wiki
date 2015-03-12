## Supervisor installation

* 1. **Install supervisor package**

`apt-get install supervisor`

* 2. **Adding workers**

New programs are given to Supervisor through configuration files

The program configuration files for Supervisor programs are found in the /etc/supervisor/conf.d directory, normally with one program per file and a .conf extension. A simple configuration for our script, saved at /etc/supervisor/conf.d/long_script.conf, would look like so:

`[program:worker]
command=/usr/local/bin/php /Users/konradturczynski/PhpstormProjects/RabbitMQTut/php/worker.php
directory=/Users/konradturczynski/PhpstormProjects/RabbitMQTut/php
autostart=true
autorestart=true
startretries=3
stderr_logfile=/var/log/rabbitworker.err.log
stdout_logfile=/var/log/rabbitworker.out.log`

`[program:worker]
command=**(path to php interpretter e.g: /usr/local/bin/php) (path to your script)**
autostart=true
autorestart=true
stderr_logfile=/var/log/long.err.log
stdout_logfile=/var/log/long.out.log`