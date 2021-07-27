Welcome to the django-fast-mobile wiki!

I had issues using supervisor to run celery tasks on the background. It took me a couple of hours googling and tweaking the code.

What I had to do:

* I created the file /etc/supervisord.conf with this content:

```
[unix_http_server]
file=/tmp/supervisor.sock

[program:django-fast-mobile_celery]
; the program (relative uses PATH, can take args)
command=/home/leonardo/django-fast-mobile/env/bin/celery -A fastmobile worker -l info

;process_name=%(program_name)s ; process_name expr (default %(program_name)s)

; directory to cwd to before exec (def no cwd)
directory=/home/leonardo/django-fast-mobile

autostart=true                ; start at supervisord start (default: true)
autorestart=true        ; when to restart if exited after running (def: unexpected)

;user=root                   ; setuid to this UNIX account to run the program
;user=leonardo

;stdout_logfile=/var/log/celery/mail_worker.log        ; stdout log path, NONE for none; default AUTO
stdout_logfile=/home/leonardo/django-fast-mobile/celery_stdout.log

;stderr_logfile=/var/log/celery/mail_worker.log        ; stderr log path, NONE for none; default AUTO
stderr_logfile=/home/leonardo/django-fast-mobile/celery_stderr.log

[supervisorctl]
serverurl=unix:///tmp/supervisor.sock

[supervisord]
nodaemon=true

;[program:myproject_celery]
;user=root
;directory=/var/www/myproject/src/
;command=/var/www/myproject/bin/celery -A myproject worker -l info

;autostart=true
;autorestart=true
;stdout_logfile=/var/log/myproject/celery.log
;stderr_logfile=/var/log/myproject/celery.err.log"
```
I had to put the log files in my project directory. The line with "user" was not necessary. It is important to have access to these files. Otherwise you get the error EACCES.



The socket and supervisord lines are necessary to run the process.

After modifying the file, you have to run (be sure virtualenv is activated):
* supervisorctl reread
* supervisorctl update
* supervisorctl status django-fast-mobile_celery

To make sure there are no errors. The final output should be:

```
django-fast-mobile_celery        RUNNING   pid 89803, uptime 0:13:22
```

These sources helped me:

* https://gist.github.com/mau21mau/9371a95b7c14ddf7000c1827b7693801
* https://www.codingforentrepreneurs.com/blog/hello-linux-celery-supervisor
* https://askubuntu.com/questions/911940/error-ini-file-does-not-include-supervisorctl-section
* https://github.com/Supervisor/supervisor/issues/695