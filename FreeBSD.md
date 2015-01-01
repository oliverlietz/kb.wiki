FreeBSD
=======

basic setup
-----------

**fetch and install updates**

    freebsd-update fetch
    freebsd-update install

**configure localization**

`/boot/loader.conf`

    kern.vty=vt # default in 11-CURRENT

`/etc/rc.conf`

    keymap="de"

`/etc/login.conf` (append to `default`)

	:charset=UTF-8:\
	:lang=en_US.UTF-8:

---

    cap_mkdb /etc/login.conf

**configure logging**

`/etc/syslog.conf`

uncomment `console.info                                    /var/log/console.log`

    touch /var/log/console.log
    chmod 600 /var/log/console.log

setup (minimal) KDE (for PIM)
-----------------------------

    pkg install xorg
    pkg install kde-workspace
    pkg install kde-runtime
    pkg install kde-baseapps
    pkg install kdepim
    pkg install krusader
    pkg install kwalletmanager
    pkg install droid-fonts-ttf

`/boot/loader.conf`

    kern.maxfiles=25000 # gamin
    kern.ipc.shmall=32768 # Qt
    kern.ipc.shmmni=1024 # Qt
    kern.ipc.shmseg=1024 # Qt

`/etc/rc.conf`

    dbus_enable="YES"
    hald_enable="YES"
    kdm4_enable="YES"
    local_startup="${local_startup} /usr/local/kde4/etc/rc.d"

`/etc/fstab`

    proc	     /proc   procfs  rw 0 0

setup as VMware guest
---------------------

    pkg install xf86-video-vmware

**setup Open Virtual Machine Tools**

    pkg install subversion
    svn checkout https://svn0.us-east.FreeBSD.org/base/releng/10.1 /usr/src/

---

    portsnap fetch
    portsnap extract
    portsnap fetch update

---

    cd /usr/ports/emulators/open-vm-tools
    make install clean

`/etc/rc.conf`

    # vmware_guest_vmblock_enable="YES"
    # vmware_guest_vmhgfs_enable="YES"
    # vmware_guest_vmmemctl_enable="YES"
    # vmware_guest_vmxnet_enable="YES"
    vmware_guestd_enable="YES"
