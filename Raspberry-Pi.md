# Verbindung

WLAN IP: 192.168.0.3

LAN IP (/etc/netctl/eth0): 192.168.1.3 / 24

Username: root

PW: 1234

WLAN-SSID: "JohoPrivat"

WLAN-KEY: "BrunoJoho"

# Python Service PREN

Anleitung: https://bbs.archlinux.org/viewtopic.php?id=174773

systemctl stop pren.service

systemctl start pren.service

Hier ist beschrieben wie man das working directory anpasst: http://stackoverflow.com/questions/13069634/python-daemon-and-systemd-service


# Netzwerk-Settings

/etc/netcl

/etc/hostapd/hostapd.conf

/etc/dhcpd.conf

/etc/systemd/system/AP.service
