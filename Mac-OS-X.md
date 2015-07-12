create a bootable installer ([Create a bootable installer for OS X Mavericks or Yosemite](http://support.apple.com/en-us/HT201372)):

    sudo /Applications/Install\ OS\ X\ Yosemite.app/Contents/Resources/createinstallmedia --volume /Volumes/Untitled --applicationpath /Applications/Install\ OS\ X\ Yosemite.app

always boot verbose ([OS X: What is Safe Boot, Safe Mode?](http://support.apple.com/en-us/HT201262)):

    sudo nvram boot-args="-v"

set hostname ([SCUTIL(8)](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man8/scutil.8.html)):

    sudo scutil --set ComputerName $HOSTNAME
    sudo scutil --set LocalHostName $HOSTNAME
    sudo scutil --set HostName $HOSTNAME.DOMAIN.TLD
    dscacheutil -flushcache

prevent from falling asleep ([PMSET(1)](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/pmset.1.html)):

    sudo pmset -a sleep 0

mount filesystem by UUID under arbitrary path ([FSTAB(5)](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man5/fstab.5.html)):

    sudo vifs
    UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX /data hfs rw

enable debug menu in Disk Utility:

    defaults write com.apple.DiskUtility DUDebugMenuEnabled 1


disable window animation:

    defaults write NSGlobalDomain NSAutomaticWindowAnimationsEnabled -bool NO

prevent `.DS_Store` file creation on remote filesystems:

    defaults write com.apple.desktopservices DSDontWriteNetworkStores true


[GParted](http://gparted.sourceforge.net) - when the system disk is fucked up and the OS X Installer can't handle it

    sudo dd if=gparted-live-0.22.0-2-i586.iso of=/dev/disk3 bs=4096

convert ISO to DMG and write to USB media ([HDIUTIL(1)](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/hdiutil.1.html)):

    hdiutil convert -format UDRW -o ubuntu-14.04.2-desktop-amd64 ubuntu-14.04.2-desktop-amd64.iso

    sudo dd if=ubuntu-14.04.2-desktop-amd64.dmg of=/dev/disk3 bs=4096
