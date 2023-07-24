# ubuntu 22.04 lts
## Digital Ocean  
3/23
- default cloud init 
    - passwd for ssh is already disabled
- no user data
- useradd for sudo group 
- turn off sshd for root
- inputrc for the bell
- vimrc
- init and systemd
```
 service --status-all
 [ + ]  apparmor
 [ + ]  apport
 [ - ]  console-setup.sh
 [ + ]  cron
 [ - ]  cryptdisks
 [ - ]  cryptdisks-early
 [ + ]  dbus
 [ - ]  grub-common
 [ - ]  hwclock.sh
 [ - ]  irqbalance
 [ - ]  iscsid
 [ - ]  keyboard-setup.sh
 [ + ]  kmod
 [ - ]  lvm2
 [ - ]  lvm2-lvmpolld
 [ + ]  multipath-tools
 [ - ]  open-iscsi
 [ - ]  open-vm-tools
 [ + ]  plymouth
 [ + ]  plymouth-log
 [ + ]  procps
 [ - ]  rsync
 [ - ]  screen-cleanup
 [ + ]  ssh
 [ + ]  udev
 [ + ]  ufw
 [ + ]  unattended-upgrades
 [ - ]  uuidd
 ```
 - installing the latest wireguard from source...not needed apparently because it is in the kernel already, just `lsmod`, `modprobe wireguard` and `wg` works
    ```
    /tmp/wireguard-linux-compat/src/compat/compat.h:38:2: error: #error "WireGuard has been merged into Linux >= 5.6 and therefore this compatibility module is no longer required."
   38 | #error "WireGuard has been merged into Linux >= 5.6 and therefore this compatibility module is no longer required."
      |  ^~~~~
    ```
- docker: https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
- change the default linux modules on boot to include wireguard: by changing the file: `/etc/modules-load.d/modules.conf` to include `wireguard`
- make ghidra user
```
ghidra@ubuntu-:~$ ls
amazon-corretto-17-x64-linux-jdk.tar.gz  amazon-corretto-17.0.6.10.1-linux-x64  data  ghidra  ghidra_10.2.3_PUBLIC  ghidra_10.2.3_PUBLIC_20230208.zip  java
```