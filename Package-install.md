* [Skype](http://www.skype.com) ou alors:
** activating "Canonical partner" as sofware source: sudo add-apt-repository "deb http://archive.canonical.com/ $(lsb_release -sc) partner"
** sudo apt-get install skype 
* [Steam](http://store.steampowered.com/)
* Firefox & nvidia drivers from distro
* Virtualbox extension pack matching the installed Virtualbox version: [here](http://download.virtualbox.org/virtualbox/). Then import in "Preferences" --> "Extensions". In order to have USB you may have to put yourself in the 'vboxusers' group
* [Dropbox](https://www.dropbox.com/install)

sudo apt-get install xbindkeys xbindkeys-config xvkbd 

sudo apt-get install meld kompare vlc inotify-tools rdiff-backup 

sudo apt-get install gimp filezilla p7zip-full plasma-widget-milou 

sudo apt-get install unison openssh-server 

sudo apt-get install grisbi hplip-gui

sudo apt-get install kuser (nouvelle GUI edition des users / groups pour KUbuntu)

=> kdesudo kuser      et se mettre dans le groups vboxusers pour avoir l'USB dans Virtualbox

Play encrypted DVDs: [doc here](https://help.ubuntu.com/community/RestrictedFormats/PlayingDVDs)
* sudo apt-get install libdvdread4
* sudo /usr/share/doc/libdvdread4/install-css.sh

Install french dictionnary and grammatical checks on an english Ubuntu:
* http://extensions.libreoffice.org/extension-center/dictionnaires-francais
* http://www.dicollecte.org/grammalecte/telecharger.php

### Problems & solutions
 to solve colorized/blue videos in Gwenview, change the video backend
 sudo apt-get install phonon-backend-vlc
 then make sure it's selected first in Settings -> Multimedia -> Audio & Video settings -> Backend -> VLC

 PDFshuffler can t write some PDF (error: "EOF marker not found"). You have to patch pyPDF as described here:
 https://bugs.launchpad.net/ubuntu/+source/pdfshuffler/+bug/656382

#### Need to change Ubuntu version Muon "software sources" for one supported by those PPA:
###### Handbrake
sudo add-apt-repository ppa:stebbins/handbrake-releases && sudo apt-get update && sudo apt-get install handbrake-cli handbrake-gtk libavcodec-extra-53
###### Periscope
sudo add-apt-repository ppa:patrick-dessalle/ppa
sudo apt-get install python-periscope zenity


## Optionnal
* gparted kparted   wine     
* kipi-plugins
* gocr pour que gimp fasse de l'OCR
* DEPRECATED In order to have good sound in MP4 videos from Android (AMR) you have to remove : libopencore-amrwb0 (0.1.2-1)

## kde-config-grub2
sudo apt-get kde-config-grub2

Don’t forget to inform KDM that you are using GRUB2 (it’s needed!). Just select ‘Grub2′ as your bootloader under ‘System Settings > Login Screen > Shutdown > Boot manager’

## uShare (DLNA server)
* https://bugs.launchpad.net/ubuntu/+source/ushare/+bug/228929
* => create upstart script in /etc/init/upstart.conf with following content: https://launchpadlibrarian.net/130301803/ushare.conf
* create symlink:  sudo ln -s /lib/init/upstart-job /etc/init.d/ushare
* sudo vi /etc/ushare.conf
* https://bugs.launchpad.net/ubuntu/+source/ushare/+bug/228929
 