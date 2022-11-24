An approach that prevents the need for installing Linux on a Windows host based VM merely to serve the installer via NFS. Thus, flattening the getting started "curve".
 
### On Windows :
Download latest [NFS server release for Windows](https://github.com/winnfsd/winnfsd/releases/).

Use [wget](https://eternallybored.org/misc/wget/) and download `mss.tar`, `mssinstaller.bsx` and `kolibri.tar` to a folder `C:\MSSInstaller`
```
WinNFSd.exe C:\MSSInstaller /installer
```
### On Target System (Linux) :
Create and boot from [Li-f-e Live USB](https://sourceforge.net/projects/cyberorg-home/files/Li-f-e/)

```
mkdir /installer
mount -t nfs -o vers=3 -o async -o noatime <windows ip>:/installer /installer
cd /installer
./mssinstaller.bsx help

# TODO - check if all the below three methods work
# Export /installer and check if it can be mounted
./mssinstaller.bsx -s ip:localhost -a trial 

# Add -s winip:<ipaddress> to installer to trigger mounting with "-o vers=3 -o async -o noatime"
./mssinstaller.bsx -s winip:<windowsip> -a trial

# Add option -s dir:<directory> to installer wherein it looks for installer files in /installer on the local/target system itself
./mssinstaller.bsx -s dir:/installer -a trial

```