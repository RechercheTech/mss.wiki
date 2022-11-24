Process to install the My sCool Server system from a Windows 10 system hosting and serving the installer via NFS. 

### Devices / Hardware needed:
1. A Windows 10 system with minimum 52 GB storage free. (This process has not yet been tried on Windows 11).

2. A target system to be installed as the MSS with minimum specs as follows:
   * Celeron Dual core processor
   * UEFI boot support
   * 4 GB RAM
   * 512 GB HDD / (1 TB preferred). Note: Disk will be formatted and all data will be lost.

3. A Cat 5e/Cat 6 patch cord or a gigabit network switch and 2 patch cords to network both the systems.

4. A minimum 8 GB USB pen drive. Note: It will be formatted and all data will be lost.
 
### On Windows :
1. Create a folder, for example `C:\MSSInstaller` on a drive which has minimum 52 GB space free. Note that the folder name should not have any spaces or special characters. Note: All the downloads in the following steps should be stored in this created folder.

2. Start download of the installer and all other files (approx 51.4 GB) present in the MSS folder accessible at this [OneDrive link](https://1drv.ms/u/s!AkGIrkSxyJcov2sT2_naBJamlG7N?e=aLhJ6V). Note: As per OneDrive requirement, you may have to sign-in to your OneDrive/Microsoft account to access the files. 

3. Use the ISO file available at the above OneDrive link or download latest [Li-f-e Live USB](https://sourceforge.net/projects/cyberorg-home/files/Li-f-e/) ISO file (check release date to determine the latest) and move to the next step.

4. Use [Rufus](https://github.com/pbatard/rufus/releases/tag/v3.20) available at the above OneDrive link or download latest. It is used to create Live USB pen drive from the ISO. You may follow these [instructions](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html?m=1) if you are not familiar with the Live USB creation process with Rufus. Note: Choose `Target system` as `UEFI`. 

5. Plug the pen drive into the Windows system's USB 3.0 port (preferred, blue coloured) and using Rufus [create the Live pen drive](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html?m=1).

6. Download latest [NFS server release for Windows](https://github.com/winnfsd/winnfsd/releases/).

7. NFS export the installer files stored in the folder created in step 1, for e.g. `C:\MSSInstaller`.
```
WinNFSd.exe C:\MSSInstaller /installer
```
### On Target System (Linux) :
Boot the target system from the created live USB pen drive. Note: Boot in UEFI mode else the installation shall fail.

```
mkdir /installer
mount -t nfs -o vers=3 -o async -o noatime <windows ip>:/installer /installer
cd /installer
./mssinstaller.bsx help

# TODO - There are 3 commands to install. Need to once check if all of them methods work and which one is the fastest given all hardware remaining same.
 
# Export /installer and check if it can be mounted
./mssinstaller.bsx -s ip:localhost -a trial 

# Add -s winip:<ipaddress> to installer to trigger mounting with "-o vers=3 -o async -o noatime"
./mssinstaller.bsx -s winip:<windowsip> -a trial

# Add option -s dir:<directory> to installer wherein it looks for installer files in /installer on the local/target system itself
./mssinstaller.bsx -s dir:/installer -a trial

```