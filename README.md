# LUC (Linux Update Checker)
(previously DUC, but I won't change the filenames 'cause I'm lazy.)

LUC is a small program that checks for updates on Linux distributions.

## Launch it on startup
To make it automatically launch on startup, open a terminal and enter these commands:

`mkdir -p ~/.config/autostart`

`nano ~/.config/autostart/duc.desktop`

Inside of Nano, put:
```
[Desktop Entry]
Type=Application
Name=Debian Update Checker
Comment=Check for Debian updates
Exec=/bin/bash /home/YOUR_USERNAME/debian-update-checker/duc.sh
Terminal=true
X-GNOME-Autostart-enabled=true
```

Replace YOUR_USERNAME with your real username.

That's it! To test it, log out and log back in and see the program automatically launch!

## Tested on
LUC has been tested on the following operating systems:
- Debian 13 with XFCE
- Lubuntu 26.04.1 LTS [with LXQt]
- Linux Mint 22.3 with XFCE
