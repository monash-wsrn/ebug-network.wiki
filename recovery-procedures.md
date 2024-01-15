## Recovery Procedures
Try these before  choosing to nuke the OS (i.e. completely deleting Ubuntu and re-installing it)
Try configuring unconfigured packages:
```
sudo dpkg --configure -a
```
Update the contents of the repositories
```
sudo apt-get update
```
Try to fix missing dependencies:
```
sudo apt-get -f install
```
Update all packages with new versions available:
```
sudo apt-get full-upgrade
```
Reinstall Ubuntu desktop:
```
sudo apt-get install --reinstall ubuntu-desktop
```
Remove unnecessary packages:
```
sudo apt-get autoremove
```
Delete downloaded packages already installed:
```
sudo apt-get clean
```
Reboot the system to see if the issue was resolved:
```
sudo reboot
```

Thanks to: https://askubuntu.com/questions/859448/is-there-a-command-to-factory-reset-ubuntu
