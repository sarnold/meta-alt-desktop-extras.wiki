New build available (see below for build info) with upstream updates and a few minor fixes.  Note the manual network start (via ifup -a) on first boot is still a requirement (at least until the problem is understood).  Additional udev scripts, etc, just made things worse.

This fork of the meta-raspberrypi layer contains both additional/modified recipes and image recipes that I find useful for various mobile tasks, as well as the mpd and remote control support.  All OS images include kernel and firmware support for a variety of USB wireless peripherals (wifi/bluetooth/3G), GPS devices, and IR remote controls (the latter requires an IR sensor).  Beyond the device support, the images include both console and basic X tools, and boot straight into a lightweight X desktop (the openbox image being the lightest).  The images below include hardfloat and vfp support, are still less than 600 MB, and will fit easily onto a small sdcard  (or make very small first two partitions).  Depending on your needs, the package feeds include even more tools such as gpsd and nginx, additional python/perl modules, etc.  To see what packages are available, either browse the feed directly (see the link below) or use the "opkg list" command (with pipe and grep) on the running system.  Updated openbox image fixes packaging/dependency issue with imlib2 and feh.

* Current images:
 - openbox image: rpi-xorg-image-raspberrypi-20131008030206.rootfs.rpi-sdimg.xz_  (recommended)
 - matchbox-sato image: rpi-sato-image-raspberrypi-20130716045502.rootfs.rpi-sdimg.xz_
* Extras:
 - Cross-toolchain and SDK: poky-eglibc-x86_64-arm-toolchain-gmae-1.4+snapshot-20130806.sh_
 - Package feed: rpihf-ipk_
 - List of packages: image_recipe_
 - Original project page: raspberrypi_mpd_image_

New: build your own image-based custom SDK/toolchain (also, even newer, erlang packages are in the feed)

Note the erlang recipes have been pushed back upstream to meta-erlang_

The cross-toolchain and SDK linked above is fairly small, since it only provides basic system library support.  For building apps against a given runtime image, you would need to find and install all the required development packages into your local SDK sysroot (which is way too much work).  The answer is building a custom image-based SDK of your very own.  To build one, start by following the README and build an RPi image (eg, rpi-xorg-image).  Then do::

$ bitbake -c populate_sdk rpi-xorg-image

(or replace the image name above with yours)

The latest commits on master provide updates for dependency resolution of *-dev packages that get installed into the SDK target.  The result should appear in the build tree sdk/ directory (the compressed size of the rpi-xorg SDK is 910 MBs, whereas the normal SDK is only 150 MBs).

Please use the issue tracker for reporting problems and requesting features, additional packages, etc.  

Below are some initial tips on what to tweak for an optimal experience.

Initial Image Setup
===================

There are now two images available, the main differences being the desktop interface and the sato dependency on the network manager package connman.  The openbox image includes tint2 and a minimal openbox menu setup, while the matchbox-sato image is based on a sato-themed matchbox desktop and minimal app setup (both images include the same set of basic applications listed on the above project page and image recipe).  The sato image may be useful for small displays and/or people new to Linux.

Download and expand one of the image files::

$ wget http://www.gentoogeek.org/files/rpi-xorg-image-raspberrypi-<image_date_stamp>.rootfs.rpi-sdimg.xz
$ xz rpi-*

Copy the image file to the card::

$ sudo dd if=rpi-xorg-image-raspberrypi-<image_date_stamp>.rootfs.rpi-sdimg of=/dev/sdX bs=4M

where /dev/sdX is your card reader device.  Boot the card the first time and check the network interfaces::

$ ifconfig -a

If you don't see properly configured network interfaces, do::

$ ifup -a

The default ethernet interface config for both images is DHCP on eth0; to change it, edit the interfaces file on the xorg image or wrestle connman on the sato image.  If you don't have the IR sensor, then you can disable the lirc daemons::

$ update-rc.d -f [lircd|lircexec] remove

Alternate image writing tool:

If your desktop runs some flavor of Windows, you can use Win32DiskImager_ to write the image file to the SDCard.

Setup MPD music folder
----------------------

You're free to expand the root partition to fill the card, however, be aware that mpd must own the music folder if you need it to update tags, etc.  The same is true for the playlist folder if you want to be able to create and manage playlists on-the-fly.  Lastly, mpd *must* own the main mpd directory in order to write its database file.  If you choose to expand the root partition, you might want to use the audio group to give write permissions to your regular user account (not sure why everything isn't group audio already; maybe another package mod is in order).

For ease of updating the music folder, either while the Pi is running or via an sdcard reader, the recommended setup is the following:

1) Expand the rootfs to somewhere between 1 and 2 GBs (the initial rootfs is a little over 500 MBs)
2) Make a vfat partition using the rest of the free space and mount it using the suggested mount line in /etc/fstab

Using the above method, the music partition will mount with full read/write permissions if you use a card reader in your desktop machine, and the mount line will use the actual mpd uid/gid for proper mpd permissions while the system is running.

Either way, you'll need to copy your music files to the mpd music folder (default is /var/lib/mpd/music) in order for mpd to see them.  See the mpd config file for helpful comments.

Create some playlists
---------------------

To get started, add some content and connect to the RPi with any mpd client that allows you to save playlists (you may need to force a re-scan of the library the first time you connect after adding new content).  Create and save some playlists; use the handy wrapper script below for loading the next playlist (no arguments required) and have fun ;)

The mpc package includes a convenience wrapper called next_mpd_playlist.sh (which you can use if desired).  Since most mpd clients support a "load playlist <name>" command, you can easily configure one or more remote buttons to load a named playlist, however, it's even more convenient to be able to load the next playlist in the playlist folder (without needing to know the name of the playlist).  To do this, you can bind the included wrapper script to a single remote button and have it cycle through all playlists in alphabetical order.

Configure empcd or lirc for your hardware
-----------------------------------------

The music player daemon mpd is installed with the default config and should work out of the box.  Edit as desired, eg, you may want to enable the pid file or specify the alsa device explicitly.

The input-event-driven mpd client empcd is installed and configured for the IPazzPort keyboard/remote.  The current function key definitions for the keyboard side more or less match the multimedia keys along the top row (but are defined as function keys so you don't have to actually press the blue "Fn" key first).  It should be obvious how to change the key mappings to match your own keyboard (don't forget to read the docs).

The lirc package includes a sizable selection of remote control configuration files, however if yours is not among them, you'll need to follow the documentation on how to create your own lirc_config_.  The Adafruit remote control project also includes an lirc config file for use with the Adafruit remote and xbmc; the latest package update (already in the package feed) now includes lirc configs for the IPazzPort remote (for now you'll need to "opkg update && opkg upgrade" to get them).  You should also add the lirc-rpi module to /etc/modules if you plan to use the IR sensor.

Poky system config
------------------

The current OpenEmbedded build system (with or without Yocto/Poky) is designed to build any of several distributions, or even a custom "distro-less" build.  The current builds linked above are based on the default "Poky" distribution and are built off the master branches of all repos.  The packaging tools are based on a simplified interface to a deb-style package format.  The packages use the suffix ".ipk" and the primary package manager tool is "opkg" (note: the two different images use the same package feed, so you can always install the available packages into either image).  Think of opkg as a simple version of apt-get and it should be fairly straight-forward.  For example, the first thing you should do after you boot the Pi with an active Internet connection is::

$ sudo opkg update
$ sudo opkg upgrade

Typing "opkg" with no arguments will give a list of commands and options (pipe the output to grep when using the "list" or "list-installed" options).  The following pages provide some additional system configuration details:

* Network_Config_

In addition to the basic network/init setup used by the rpi-xorg image, there are also systemd and various network manager options (there are packages for connman and NetworkManager, but wicd doesn't seem to have and existing recipe in the usual places).  Feel free to build/try them...

Build details
-------------

Note: The xorg desktop piece is now broken out as meta-alt-desktop-extras_.  If you plan to build from source, you'll need to clone both repositories and add both of them to bblayers.conf.  The new repo should work equally well with meta-ti (eg, beaglebone) or other machine layers.

Current rpi-xorg image build info and layer config:

::

 BB_VERSION        = "1.20.0"
 BUILD_SYS         = "x86_64-linux"
 NATIVELSBSTRING   = "Ubuntu-12.04"
 TARGET_SYS        = "arm-poky-linux-gnueabi"
 MACHINE           = "raspberrypi"
 DISTRO            = "poky"
 DISTRO_VERSION    = "1.5"
 TUNE_FEATURES     = "armv6 vfp callconvention-hard arm1176jzfs no-thumb-interwork"
 TARGET_FPU        = "vfp"
 meta
 meta-yocto
 meta-yocto-bsp    = "master:39388bd7267c5c75d12b2d992ee58c7e518d8e10"
 meta-raspberrypi  = "master:d78e6980ee3f801f002d5f9cab20de4db7924b25"
 meta-erlang       = "master:34dbab67991b161112360f32dde1c61496616223"
 meta-oe
 meta-gnome
 meta-networking
 meta-filesystems
 meta-multimedia
 meta-efl
 meta-xfce         = "master:0ffc5f7ae91d06fb8e1d71e0b7cd08b94cad9060"

For now, see the readme_ for more info.

.. _rpi-xorg-image-raspberrypi-20131008030206.rootfs.rpi-sdimg.xz: http://www.gentoogeek.org/files/rpi-xorg-image-raspberrypi-20131008030206.rootfs.rpi-sdimg.xz
.. _rpi-sato-image-raspberrypi-20130716045502.rootfs.rpi-sdimg.xz: http://www.gentoogeek.org/files/rpi-sato-image-raspberrypi-20130716045502.rootfs.rpi-sdimg.xz
.. _poky-eglibc-x86_64-arm-toolchain-gmae-1.4+snapshot-20130806.sh: http://www.gentoogeek.org/files/poky-eglibc-x86_64-arm-toolchain-gmae-1.4+snapshot-20130806.sh
.. _rpihf-ipk: http://www.gentoogeek.org/rpihf-ipk/
.. _raspberrypi_mpd_image: http://www.gentoogeek.org/steves_world/raspberrypi_mpd_image_html
.. _meta-erlang: https://github.com/sarnold/meta-erlang
.. _image_recipe: https://github.com/sarnold/meta-raspberrypi/blob/master/recipes-core/images/rpi-xorg-image.bb
.. _Win32DiskImager: http://sourceforge.net/projects/win32diskimager/
.. _lirc_config: https://wiki.archlinux.org/index.php/Lirc#Making_a_configuration_file
.. _Network_Config: https://github.com/sarnold/meta-raspberrypi/wiki/Network-Config
.. _meta-alt-desktop-extras: https://github.com/sarnold/meta-alt-desktop-extras
.. _readme: https://github.com/sarnold/meta-raspberrypi/