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

++ Configure the poller script

Open /usr/share/sunnypoller/config.php in your favorite editor and set the $hostname, $pw and $sunnyTokenPath:

    vi /usr/share/sunnypoller/config.php

/***********TO CONFIGURE************/
$hostname="https://<YOUR HOSTNAME OR IP>";
$pw="<YOUR SMA USER PASSWORD>";
$sunnyTokenPath=".";
/***********END TO CONFIGURE************/

The script is ready to run now, you can test it by entering the sunnypoller dir and running this php command:

    cd /usr/share/sunnypoller/
    php /usr/share/sunnypoller/getSunnyboyStats.php

If you get no error and the sunnydata.json file is updated, the pollerscript is ready for action

++Set up a serivce with systemd
+++Add the system.service file:



