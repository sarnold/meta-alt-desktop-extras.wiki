What's In This Layer?
---------------------

This layer is a combination of image recipes and configuration variables (some are rpi machine-specific, but many are just build configuration tweaks usable with other BSP layers) along with both new and modified recipes for "lightweight" images using only sysvinit and static configuration (ie, no active network managers).  Both custom console and Xorg openbox images support the same mpd and lirc setup, and contain the same set of console apps and development tools.  The default user in all images is "rpi" (password "raspberrypi").  The xorg-openbox-image.bb recipe adds a lightweight X desktop and some (hopefully) useful applications, along with a graphical login manager.

Build Info and Packages
-----------------------

* console-image-plus
 - audio
  + alsa (using meta-raspberrypi for device/mixer config) with mpd, mpc, empcd
  + jack (and rt-group-sched), fluidsynth, and sox
 - hardware and platform tools
  + sysfs, i2c, and usb tools
  + ext, ntfs, and vfat tools
  + rpi-gpio, rpio, and wiringpi
 - development tools and compilers
  + gnat-gcc, erlang, vala, lua, vala, guile, bison, flex, yasm, gdb, vim, diffutils
 - network tools
  + links, irrsi, mc, smbfs, wget, curl
* xorg-openbox-image
 - desktop apps
  + xfmpc, pcmanfm, imagemagick, feh, mupdf, gkrellm
 - development tools
  + geany, gvim, leafpad
 - network tools
  + midori, xchat, pidgin, gnome-bluetooth

Build Configuration
-------------------

Local configuration settings, both upstream and custom from local.conf::

  ## Machine-specific options
  MACHINE = "raspberrypi"
  # get rid of border on display
  #DISALE_OVERSCAN ?= "0"
  # possible values are 1 (DVI only) or 2 (hdmi with audio)
  DEFAULT_AUDIO_OUT = "2"
  
  ## image/build-specific options
  # possible values are internal or external
  CUSTOM_FEED_CONFIG ?= "external"
  # set internal feed URL
  CUSTOM_FEED_URL = "your.domain.com"
  # set the following parameters here
  DEFAULT_TIMEZONE ??= "PSTPDT8"
  # for real-time audio support (includes RT_GROUP_SCHED)
  KERNEL_ENABLE_CGROUPS ??= "1"
  # set some pkgconfig options (either here or a distro conf file)
  PACKAGECONFIG_pn-mpd = "mad lame id3tag"
  PACKAGECONFIG_pn-libav = "bzip2 jack mp3lame x264"
  PACKAGECONFIG_pn-sox = "alsa mad id3tag lame"
  PACKAGECONFIG_pn-fluidsynth = "jack sndfile"
  PACKAGECONFIG_pn-openbox = "imlib2 xrandr xcursor startup-notification"
  PACKAGECONFIG_pn-libxfce4ui = "gladeui startup-notification"
  PACKAGECONFIG_pn-vim = "acl gtkgui x11"
  
  DISTRO = "poky"
  DISTRO_FEATURES_append = " pam x11 "
  
  PACKAGE_CLASSES = "package_ipk"
  IMAGE_ROOTFS_EXTRA_SPACE = "208896"
  
  JAVA = ",java"
  JAVA_arm = ",java"
  FORTRAN = ",fortran"
  FORTRAN_forcevariable = ",fortran"
  RUNTIMETARGET_append_pn-gcc-runtime = " libquadmath"

Layer settings from (rpi) bblayers.conf::

  POKYROOT = "/path/to/poky"
  
  BBLAYERS ?= " \
    ${POKYROOT}/meta \
    ${POKYROOT}/meta-yocto \
    ${POKYROOT}/meta-yocto-bsp \
    ${POKYROOT}/meta-raspberrypi \
    ${POKYROOT}/meta-alt-desktop-extras \
    ${POKYROOT}/meta-erlang \
    ${POKYROOT}/meta-openembedded/meta-oe \
    ${POKYROOT}/meta-openembedded/meta-gnome \
    ${POKYROOT}/meta-openembedded/meta-networking \
    ${POKYROOT}/meta-openembedded/meta-filesystems \
    ${POKYROOT}/meta-openembedded/meta-multimedia \
    ${POKYROOT}/meta-openembedded/meta-efl \
    ${POKYROOT}/meta-openembedded/meta-xfce \
  "

  BBLAYERS_NON_REMOVABLE ?= " \
    ${POKYROOT}/meta \
    ${POKYROOT}/meta-yocto \

Feel free to clone and build your own.  It's fun and educational!