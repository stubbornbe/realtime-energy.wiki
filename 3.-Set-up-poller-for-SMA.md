# Intro

The SMA poller code is php based, for this wiki I'll install the script in the /usr/share/sunnypoller directory.

## Install packages
To get the poller running, we'll need php and php-curl

apt update
apt install php php-curl

## Put files in place

Create the target directory for the SMA poller:

    mkdir /usr/shared/sunnypoller

Put the contents of the [sunnypoller](https://github.com/stubbornbe/realtime-energy/tree/main/sunnypoller) in the folder, it should look like this now:

    ls /usr/share/sunnypoller/
    config.php  getSunnyboyStats.php  sunnydata.json  sunnyToken.txt

## Configure the poller script

Open /usr/share/sunnypoller/config.php in your favorite editor and set the $hostname, $pw and $sunnyTokenPath:

    vi /usr/share/sunnypoller/config.php

$hostname="https://<YOUR HOSTNAME OR IP>";<br />
$pw="<YOUR SMA USER PASSWORD>";<br />
$sunnyTokenPath=".";

The script is ready to run now, you can test it by entering the sunnypoller dir and running this php command:

    cd /usr/share/sunnypoller/
    php /usr/share/sunnypoller/getSunnyboyStats.php

If you get no error and the sunnydata.json file is updated, the pollerscript is ready for action

## Set up serivces with systemd
### Add the system.service file:

    touch /etc/systemd/system/sunnypoller.service
    vi /etc/systemd/system/sunnypoller.service

And put this data in:

    [Unit]
    Description=Polls Sunnyboy values
    After=network.target
    
    [Service]
    User=root
    Group=www-data
    WorkingDirectory=/usr/share/sunnypoller/
    ExecStart=/usr/bin/php getSunnyboyStats.php

### Add the system.timer file:

    touch /etc/systemd/system/sunnypoller.timer 
    vi /etc/systemd/system/sunnypoller.timer 

And put this data in:

    [Unit]
    Description="Run sunnypoller.service every 5 seconds"
    
    [Timer]
    OnBootSec=1min
    OnUnitActiveSec=1s
    Unit=sunnypoller.service
    
    [Install]
    WantedBy=multi-user.target

## Activate and start:

    systemctl daemon-reload
    systemctl enable sunnypoller.timer
    systemctl start sunnypoller.timer

## Verify if it works:
systemctl status sunnypoller.timer

![image](https://github.com/user-attachments/assets/3ca61318-fc15-401d-8d93-9321fec7e929)

The poller will automatically start on boot and auto restart if it's stuck. You should see new values appear every 5 seconds in /usr/share/sunnypoller/sunnydata.json:

    tail -f /usr/share/sunnypoller/sunnydata.json

We're done here