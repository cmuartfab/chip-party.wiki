DON'T mess with `/etc/network/interfaces` like it says [here](https://bbs.nextthing.co/t/headless-no-screen-setup-for-wifi-and-vnc/1992).  Instead use the NetworkManager from command-line:

`sudo nmcli co`: 
list all connections

`nmcli device wifi list`:
list all available networks

`nmcli device wifi connect '(your wifi network name/SSID)' password '(your wifi password)' ifname wlan0`:
connect to a wifi network; will reconnect to it on reboot
