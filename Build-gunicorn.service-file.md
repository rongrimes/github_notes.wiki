```
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=my-userid
Group=www—data

WorkingDirectory=/home/my-usrid/proj—project
ExecStart=/home/my-userid/myproj-env/proj-project/bin/gunicorn --access—loqfile - --workers 3 \
                                      --bind unix:/home/my-userid/proj-project/myproject.sock

[Install]
WantedBy=multi—user.target
```