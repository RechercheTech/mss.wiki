Process to install the My sCool Server system from a Windows 10 system hosting and serving the installer via NFS. 

### Devices / Hardware needed :
1. A Windows 10 system with minimum 55 GB storage free. (This process has not yet been tried on Windows 11).

2. A target system to be installed as the MSS with minimum specs as follows:
   * Celeron Dual core processor
   * UEFI boot support
   * 4 GB RAM
   * 512 GB HDD (1 TB preferred). Note: Disk will be formatted and all data will be lost.

3. A Cat 5e/Cat 6 patch cord or a gigabit network switch and 2 patch cords to network both the systems.

4. A minimum 8 GB USB pen drive. Note: It will be formatted and all data will be lost.
 
### On Windows :
1. Create a folder, for example `C:\MSSInstaller` on a drive which has minimum 55 GB space free. Note that the folder name should not have any spaces or special characters. Note: All the downloads in the following steps should be stored in this created folder.

2. Start download of all the files (approx 51.4 GB) present in the MSS folder accessible at this [link](https://1drv.ms/u/s!AkGIrkSxyJcov2sT2_naBJamlG7N?e=FBrtc7). Note: As per OneDrive requirement, you may have to sign-in to your Microsoft account to access the files. 
Tip: Set up a Onedrive folder sync on Windows instead of trying to download via a browser. This may allow you to continue the download with interruptions.

3. Use the ISO file available at the above download link or download latest [Li-f-e Live USB](https://sourceforge.net/projects/cyberorg-home/files/Li-f-e/) ISO file (approx 3.6 GB) and move to the next step.

4. Use `Rufus` available at the above download link or [download latest](https://github.com/pbatard/rufus/releases/tag/v3.20). It is used to create Live USB pen drive from the ISO. Note: Choose `Target system` as `UEFI`. 

5. Plug the pen drive into the Windows system's USB 3.0 port (preferred, blue coloured) and using Rufus, create the Live USB bootable pen drive. You may follow these [instructions](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html?m=1) if you are not familiar with the Live USB creation process with Rufus.

6. Use `WinNFSd` available at the above download link or download latest [NFS server release for Windows](https://github.com/winnfsd/winnfsd/releases/).

7. NFS export the installer files stored in the folder created in step 1, for e.g. `C:\MSSInstaller` by typing the following commands in a Command Prompt window -
```
cd C:\MSSInstaller
WinNFSd.exe C:\MSSInstaller /installer
```
### On Target System (Linux) :
Boot the target system from the created live USB pen drive. Note: Boot in UEFI mode else the installation shall fail.

```
mkdir /installer
mount -t nfs -o vers=3 -o async -o noatime <windows ip>:/installer /installer
cd /installer

# TODO - There are 3 commands to install and all should work. Just need to once check if all of the methods 
# work and which one is the fastest given all hardware remaining same.
 
# Method 1: Export /installer and check if it can be mounted
./mssinstaller.bsx -s ip:localhost -a trial 

# Method 2: Add -s winip:<ipaddress> to installer to trigger mounting with "-o vers=3 -o async -o noatime"
./mssinstaller.bsx -s winip:<windowsip> -a trial

# Method 3: Add option -s dir:<directory> to installer wherein it looks for installer files in /installer on the local/target system itself
./mssinstaller.bsx -s dir:/installer -a trial

# To see all available options for the installer
./mssinstaller.bsx help

```

### Support :
For any help needed with the above, do feel free to book a no-obligation session [herein](https://booking.myscoolserver.com/#/customer/sales).

Note: For those comfortable with Linux, [get in touch](https://booking.myscoolserver.com/#/customer/sales) for a more easy method to download and install till we publish the documentation for the same.