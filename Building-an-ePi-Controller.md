# Building an ePi server

* Download and burn base Raspbian-Lite OS build
* Clone and build the project
* Install **xserver** and **xinit**
```
sudo apt install xserver xinit x11-xserver-utils
```
* Create the mount directory for USB driver
```
sudo mkdir /mnt/share
sudo chown pi /mnt/share
```


Need to add sys_admin capabilities
```
sudo setcap cap_sys_admin+ep controller
```