The console and openbox images are the old-school manual config process, similar to the classic debian network config.  Note that interfaces set to "auto" are supposed to start on boot; note also that you can use wifi-radar to scan for APs if you don't know the ssid names in advance (you should be root for the following commands, otherwise prefix them with "sudo").

For the matchbox-sato image, you can let connmand do its thing, as well as try the desktop applet.  If you'd rather fall back to using the interfaces file, then you can either 1) disable the startup of connmand, or 2) remove the connman-related packages (you can always re-install from the feed).  I had weird results using the applet with wireless; YMMV.

For the basic xorg desktop image, there is no GUI network manager to speak of; other than wpa passphrases and the like, all network configuration is done in /etc/network/interfaces.  The interfaces file is pre-configured with some default interfaces, so may need to be adapted to your needs.  To view/edit the default config::

$ sudo vim /etc/network/interfaces

Most things should Just Work, however, wireless access may need some extra configuration.  Also, on the first boot of a new image, networking doesn't start (subsequent boots are fine).  For initial wireless config, boot the Pi with the wifi adapter plugged in and the AP in range, then generate your wpa key config::

# wpa_passphrase <your_ssid> <your_wpa2_passphrase> >> /etc/wpa_supplicant.conf

This will append a "network" section to the config file with the AP name and your (encoded) key.  To test it, try the following command::

# ifup wlan0

You should see it obtain an IP address and echo some DNS servers, etc.  If it fails to get a DHCP lease, then check your settings in /etc/wpa_supplicant.conf and make sure the ssid and human version of the psk are correct.  Once you have a working wpa config, then you should be able to use wifi-radar to connect and disconnect; if using WPA/WPA2, you should set the "driver" to "wext" in the connection config.

If you don't want to use the current GUI/cli to manipulate the wifi interface, you can try one of the following two configs.  To start the wlan0 interface on boot, once you have a network block in your wpa_supplicant.conf, you can add the following to the main part of the config so it looks like this:

::

 ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
 update_config=1
 ap_scan=1  <=  add this line

and leave the network block as-is.  Then edit /etc/network/interfaces and replace the existing wlan0 section with something like the following, substituting static network info for dhcp as needed:

::

 auto wlan0
 iface wlan0 inet dhcp
        wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

Note the last line is now "wpa-conf" instead of "wpa-roam".  For multiple networks, you need to name each network block in the wpa_supplicant.conf file like this:

::

 id_str="my_id"

where "my_id" is something like "work" or "home".  Then use the same id as the interface name in the /etc/network/interfaces file instead of wlan0 (if you leave the line with "default" uncommented it should work with the default network block, ie, without a name).