**custom linux install on latitude rugged**

the idea was to start with a debian 9.6 netinst, install xorg and bspwm and customize it

still a WIP / learning experience, i am no linux expert
* distro: debian 
* wm: bspwm
* terminal: rxvt
* shell: bash
* dotfiles https://github.com/amidonc/.dotfiles

**start debian install**

    boot debian 9.6 netinst install media
      advanced option
        expert install **or** graphic expert install
    choose language
      language
      country, territory, area	
      default locale
      addiditonal locales
    configure keyboard
    detect and mount cd-rom
    load installer components from cd
    detect network hardware
    configure the network
    hostname
    domain name
    setup users and passwords
      shadow passwords - yes
      allow login as root - i choose no and use sudo
      full name
      username
      password
    configure clock
      set clock using NTP - yes
      select timezone
    detect disk
    partition disks
      partitioning method - guided, use entire disk, set up encrypted LVM
      select disk
      partitioning scheme - seperate home, var and tmp partitions
      encryption password
      name the volume group
      finish and write changes to disk
    install base system
      linux-image-amd64
      targeted
      configure package manager
        network mirror - yes, http
	non-free - yes, bluetooth and intel i915 firmwares are non-free
	contrib -  yes
	enable source: yes
	  security update: yes
	  release updates: yes
	  backported software: no
    select and install software
      package survey - no
      select only SSH server and standard system tools
    install grub bootloader
      force grub to EFI - yes
    finish the installation
    set clock to UTC - yes
	
**update system**

   `sudo apt update`
	
**install core packages, include apt-listbugs when running testing or unstable**

   `apt install vim apt-listbugs build-essential firmware-atheros firmware-misc-nonfree `
   `sudo reboot`
   
**update to buster / unstable**

`sudo vi /etc/apt/sources.list`

	## comment out old sources, update with buster / unstable
	deb http://ftp.us.debian. org/debian buster main contrib non-free
	deb-src http://ftp.us.debian.org/debian buster main contrib non-free

	deb http://ftp.us.debian.org/debian-security/ buster/updates main contrib non-free
	deb-src http://ftp.us.debian.org/debian-security/ buster/updates main contrib non-free

	deb http://ftp.us.debian.org/debian buster-updates main contrib		
	deb-src http://ftp.us.debian.org/debian buster-updates main contrib

**update package list**

  `sudo apt update`

**peform a full system upgrade**

  `sudo apt full-upgrade`

     configuring libc6
     restart services without asking: yes
      
## reboot
  `sudo reboot`

## do a bit of cleanup

    sudo apt autoremove
    sudo apt clean
    dpkg --list |grep "^rc" | cut -d " " -f 3 | xargs sudo dpkg --purge


start installing X and a window manager
## xorg

`sudo apt install xorg xcb xdg-utils lightdm slick-greeter plymouth plymouth-theme upower pulseaudio pavucontrol accountsservice git curl scrot feh rxvt-unicode bspwm rofi sxhkd xbacklight compton dunst libnotify-bin rsync i3lock network-manager network-manager-gnome librsvg2-bin`

**copying and modifying config files**

copy bspwm and sxhkdrc

    mkdir -p ~/.config/bspwm ~/.config/sxhkdrc

    cp /usr/share/doc/bspwm/examples/bspwmrc ~/.config/bspwm/bspwmrc

    cp /usr/share/doc/bspwm/examples/sxhkdrc ~/.config/sxhkd/sxhkdrc

    chmod +x ~/.config/bspwm/bspwmrc


**plymouth configuration**

sudo vim /etc/initramfs-tools/modules

    intel_agp
    drm
    i915 modeset=1

`sudo service [lightdm|kdm|gdm|mdm] restart`

**open up terminal**

    <super> + enter

01
$ xdpyinfo | grep dimensions
01
dimensions:    1366x768 pixels (361x203 millimeters)
Here my resolution is 1366×768. I am going to find the line #GRUB_GFXMODE=640x480 in /etc/default/grub , uncomment the line and add in my resolution. Making it

GRUB_GFXMODE=1366x768
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

sudo update-grub2

***

sudo service systemd-networkd start

nmtui-connect

** configure git**
 
git config --global user.name "user_name"

git config --global user.email "email_id"
