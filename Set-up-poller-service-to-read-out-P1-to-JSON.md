# Set up poller service to read out P1 to JSON

The setup described is done on a VMware based Debian 12.8 Linux.
The folder I'll be using for my poller application is /usr/share/tellerpoller/

## Install necessary packages

To get the poller running, we'll need Python3, some additional modules and systemd (but thats already in place)
apt-get update
apt-get install python3-serial python3-crcmod python3-json

## Put files in place

Log in on your Linux with sufficient permissions.

Create the target directory for the tellerpoller:
`mkdir /usr/share/tellerpoller/`

Put the contents of the [tellerpoller folder](https://github.com/stubbornbe/realtime-energy/tree/main/tellerpoller) in the folder, it should look like this now:
`ls /usr/share/tellerpoller/`
`tellerdata.json  tellerpoller.py`

## Make serial port accessible

chmod o+rw /dev/ttyUSB0
