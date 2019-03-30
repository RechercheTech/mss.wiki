The steps for enabling Wacom CTL4100WL on pristine 1604 and 1804 MSS -

1. Install Bluetooth support packages

```
apt-get install bluetooth gnome-bluetooth blueman
```

2. Install input-wacom kernel driver as per instructions at https://github.com/linuxwacom/input-wacom/wiki/Installing-input-wacom-from-source (Only needed on 16.04).  Specifically these steps -

```
wget -c https://github.com/linuxwacom/input-wacom/releases/download/input-wacom-0.42.0/input-wacom-0.42.0.tar.bz2
tar xvjf input-wacom-0.42.0.tar.bz2
cd input-wacom-0.42.0/
if test -x ./autogen.sh; then ./autogen.sh; else ./configure; fi && make && sudo make install || echo "Build Failed"
```

This installed and worked without restart even though had noticed an error during the make step -

```
make[2]: Entering directory '/usr/src/linux-headers-4.10.0-42-generic'
  INSTALL /home/mssadmin/input-wacom-0.42.0/4.5/wacom.ko
At main.c:158:
- SSL error:02001002:system library:fopen:No such file or directory: bss_file.c:175
- SSL error:2006D080:BIO routines:BIO_new_file:no such file: bss_file.c:178
sign-file: certs/signing_key.pem: No such file or directory
  INSTALL /home/mssadmin/input-wacom-0.42.0/4.5/wacom_w8001.ko
At main.c:158:
- SSL error:02001002:system library:fopen:No such file or directory: bss_file.c:175
- SSL error:2006D080:BIO routines:BIO_new_file:no such file: bss_file.c:178
sign-file: certs/signing_key.pem: No such file or directory
  DEPMOD  4.10.0-42-generic
make[2]: Leaving directory '/usr/src/linux-headers-4.10.0-42-generic'
```

3. Then wanted to install libwacom for controlling Wacom tablet settings which are available to be tweaked via GNOME Control Center Wacom tablet applet which I am not sure is available for Mate or how to make it available. Note that libwacom packages were already available on both 16.04 and 18.04 but I did not know till I was ahead with the steps below. 

 Tried the steps from here - https://github.com/linuxwacom/libwacom/wiki
```
git clone https://github.com/linuxwacom/libwacom.git
sudo apt-get install build-essential libgudev-1.0-dev libxml++2.6-dev
sudo apt-get install libtool (if not done results in an error in d.)
cd libwacom 
./autogen.sh --prefix=/usr --libdir=/usr/lib/x86_64-linux-gnu/; 
```

Fine till here but no Wacom control panel available even now in Controlcenter in MATE. This is needed where a teacher may be using a laptop as a MSS client and there may be a need to control / restrict the Wacom tablet input to a particular viewport i.e. of the projector.

**The Hack**

Found some answers herein - https://ubuntu-mate.community/t/wacom-control-panel/3028/21

```
sudo apt-get install gnome-control-center
```
```
sudo vi /usr/share/applications/gnome-control-center.desktop 
```
and add ```MATE;``` at the end of ```OnlyShowIn=GNOME;Unity;```
```
sudo vi /usr/share/applications/gnome-wacom-panel.desktop
```
and add ```MATE;``` at the end of ```OnlyShowIn=GNOME;Unity;```

Now from CLI run ```gnome-control-center``` again and then the Wacom Control Panel therein. Be sure to do that as normal user and not root. 

At this stage, noticed that I had missed the final 2 steps in the libcom installation. Yet Wacom tablet was being recognised in 16.04 gnome control panel but not in 18.04 which meant that libwacom was already there but some data files required to identify this tablet may be missing.
 
But in 16.04 it was crashing when trying multi-monitor settings. This is the error detail of the crash - https://ubuntu-mate.community/t/wacom-control-panel/3028/22 . Went ahead with the next 2 steps -

```
make
sudo make install
```

**Final status**
 
_Issues:_
1. It still crashes in 16.04 for multi-monitor settings but recognises the tablet and stylus just fine. Have note been able to test the settings for the stylus. 
2. On 18.04 tablet is recognised in gnome control panel but not the stylus which means that left-right hand swapping may not be possible and pressure sensitivity settings won't work. Multi-monitor settings don't cause a crash but have not tested with two displays.
 
_To do:_
1. Fix above two issues
2. Need to test with a system with two displays.

_Troubleshooting:_

Problem - "No adaptor found" when trying to connect to the tablet via bluetooth manager.
Solution - Adaptor found again with poweroff and power on, not with a reboot.