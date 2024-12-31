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
    sunnydata.json  sunnypoller.php