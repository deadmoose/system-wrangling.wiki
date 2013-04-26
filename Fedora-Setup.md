
# Install Software
## Yum
* tcsh ack
* NetworkManager-openvpn
* maven ant
* vim-enhanced vim-X11 vim-command-t
* git git-svn mercurial svn cvs
* pidgin pidgin-otr
* gimp

## 3rd party
* [Chrome](https://www.google.com/intl/en/chrome/browser/)
* [Dropbox](http://dropbox.com/)

# Disable SELinux
Edit /etc/selinux/config, set "SELINUX=disabled", reboot.

# Java
*Insert hoopjumping here*

# Vlc
    yum localinstall --nogpgcheck http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-18.noarch.rpm http://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-18.noarch.rpm
    yum install vlc
