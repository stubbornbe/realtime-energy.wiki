# Set up poller service to read out P1 to JSON

The setup described is done on a VMware based Debian 12.8 Linux.
The folder I'll be using for my poller application is /usr/share/tellerpoller/

## Install necessary packages

To get the poller running, we'll need Python3, some additional modules and systemd (but thats already in place)

    apt update
    apt install python3-serial python3-crcmod python3-tabulate setserial

## Put files in place

Log in on your Linux with sufficient permissions.

Create the target directory for the tellerpoller:

    mkdir /usr/share/tellerpoller/

Put the contents of the [tellerpoller folder](https://github.com/stubbornbe/realtime-energy/tree/main/tellerpoller) in the folder, it should look like this now:

    ls /usr/share/tellerpoller/
    tellerdata.json  tellerpoller.py

## Make serial port accessible

If you're using VMware like me, you can map the hardware from host to guest by editing the Guest machine.
I'm using a P1 to USB cable, so I added an USB controller to my guest machine and mapped the device:

![image](https://github.com/user-attachments/assets/3faf15bf-31c9-4dcb-bfb7-ee5db920d943)

Check if a serial device is found after linking:

    grep -i 'tty' /var/log/dmesg

![image](https://github.com/user-attachments/assets/f888cebe-e403-4945-8ef5-febffdb0505a)

You should find some messages indicating what device to use.

Make the chosen serial accessible to users:

    chmod o+rw /dev/ttyUSB0

You should be able to dump data from the meter with this command ( And stop it by pressing ctrl+] ):

    python3 -m serial.tools.miniterm /dev/ttyUSB0 115200 --xonxoff

If it fails check if you're selecting the correct serial ports and check with supplier of your meter what serial settings should be used, although I think all P1 ports use the same baud and stop bits.

Presuming we have the communication part up and running, it's time to set up our script and service.

## Configure the poller script

Open /usr/share/tellerpoller/tellerpoller.py in your favorite editor and set the serialport variable to the correct port:

    vi /usr/share/tellerpoller/tellerpoller.py

`# Change your serial port here:`

`serialport = '/dev/ttyUSB0'`

The script is ready to run now, you can test it by running this command:

    python3 /usr/share/tellerpoller/tellerpoller.py

You can stop the script with ctrl+c, if everything worked out, a tellerdata.json should be present in your current directory now. You can remove the testfile afterwards with rm tellerdata.json.

The poller script is ready for action, lets link that to a service now.

## Set up a serivce with systemd

### Add the system.service file:

    touch /etc/systemd/system/tellerpoller.service
    vi /etc/systemd/system/tellerpoller.service

And put this data in:

    [Unit]
    Description=Keeps the python teller poller alive
    After=network.target
    
    [Service]
    Type=simple
    User=root
    Group=root
    WorkingDirectory=/usr/share/tellerpoller/
    ExecStart=/usr/bin/python3 /usr/share/tellerpoller/tellerpoller.py
    Restart=always
    RestartSec=30
    
    [Install]
    WantedBy=multi-user.target

### Activate and start:

    systemctl daemon-reload
    systemctl enable tellerpoller.service
    systemctl start tellerpoller.service

### Verify if it works:

    systemctl status tellerpoller.service

If you're all green, the pollerservice is running now:

![image](https://github.com/user-attachments/assets/06e98e7f-2256-4915-9165-b39d0ae08754)

The poller will automatically start on boot and auto restart if it's stuck. You should see new values appear every second in /usr/share/tellerpoller/tellerdata.json:

    tail -f /usr/share/tellerpoller/tellerdata.json

We're done here