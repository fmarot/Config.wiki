__TOC__

### Gwenview is run instead of Dolphin to open a directory
In KUbuntu 14.04, Firefox (and others) open Gwenview instead of Dolphin to open a directory.
Solution is:
`sudo vi /usr/share/applications/mimeinfo.cache`
and make sure the following line is ordered as:
`inode/directory=kde4-dolphin.desktop;kde4-gwenview.desktop;kde4-k4dirstat.desktop;`

### Switch left / right channels thanks to Pulse audio
Problem is my speackers are wrongly connected. And wrong left/rith audio is disturbing in games (like Metro Last Light for exemple).
Solution is to configure pulse (and alsa to use pulse as alsa is used by the Metro game):
#### Configure pulse audio
sudo vi /etc/pulse/default.pa

load-module module-remap-sink sink_name=reverse-stereo master=1 channels=2 master_channel_map=front-right,front-left channel_map=front-left,front-right
set-default-sink reverse-stereo

Then restart the service:

sudo service pulseaudio restart
pulseaudio --kill
pulseaudio --start

Test your stereo speakers:

speaker-test -c2 -l1 -twav

#### Configure alsa to go through pulse
vi ~/.asound.conf
	pcm.pulse {
		type pulse
	}

	ctl.pulse {
		type pulse
	}

	pcm.!default {
		type pulse
	}
	ctl.!default {
		type pulse
	}
#### Configure kde
In settings -> Mutlimedia -> Audio & video select the "Remapped..." device as the prefered one fr everything


### Misc
To re-enable the right control in KUbuntu 14.04:
http://askubuntu.com/a/468651/168924

sudo kate /etc/hosts
penser à commenter la ligne de l'ordi courant car définit en 127.0.0.1
	192.168.0.1	fra
	192.168.0.2	violaine
	192.168.0.4	fra-laptop
	192.168.0.101	printer

Pour éviter que la session soit vérouillée apres sleep / hibernate:
sudo kate /etc/default/acpi-support   => voir LOCK_SCREEN

Pour mettre firefox par defaut dans KDE:
System settings -> Default App --> Web browser:    firefox -new-tab

Pour remettre GRUB apres install d'un second Linux:
sudo update-grub2
puis sudo grub-install /dev/sda
ou sudo grub-install /dev/sdb

KDE - numlock on startup: K-Menu->System Setting->Keyboard -> "NumLock on KDE Startup"

#### bashrc
kdesudo kate /etc/bash.bashrc

	export ANT_HOME="/media/Data2/Dev/Libs/ant"
	export ANT_BIN="/media/Data2/Dev/Libs/ant/bin"
	export GROOVY_HOME="/media/Data2/Dev/Libs/groovy"
	export GROOVY_BIN="/media/Data2/Dev/Libs/groovy/bin"
	#export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64"
	#export JAVA_BIN="/usr/lib/jvm/java-7-openjdk-amd64/bin"
	export JAVA_HOME="/media/Data2/Dev/Libs/java"
	export JAVA_BIN="/media/Data2/Dev/Libs/java/bin"
	export GRAILS_HOME="/media/Data2/Dev/Libs/grails"
	export GRAILS_BIN="/media/Data2/Dev/Libs/grails/bin"
	export M2_HOME="/media/Data2/Dev/Libs/maven"
	export M2="/media/Data2/Dev/Libs/maven/bin"
	export ANDROID_SDK_TOOLS="/media/Data2/Dev/Libs/android-sdk-linux_86/tools"
	export APPENGINE_HOME="/media/Data2/Dev/Libs/appengine-java-sdk-1.3.5"
	export EASYANT_HOME="/media/Data2/Dev/Libs/easy-ant/"
	export PATH="$ANT_BIN:$GROOVY_BIN:$JAVA_BIN:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:$GRAILS_BIN:$M2:$ANDROID_SDK_TOOLS:$APPENGINE_HOME:$EASYANT_HOME"

#### etc/environment
Pour que Groovy soit pris en compte quand on lance groovy depuis un script sh (par exemple monitorMtab.sh):
kdesudo kate /etc/environment

	ANT_HOME="/media/Data2/Dev/Libs/ant"
	ANT_BIN="/media/Data2/Dev/Libs/ant/bin"
	GROOVY_HOME="/media/Data2/Dev/Libs/groovy"
	GROOVY_BIN="/media/Data2/Dev/Libs/groovy/bin"
	JAVA_HOME="/media/Data2/Dev/Libs/java"
	#JAVA_HOME="/media/Data2/Dev/Libs/JDK/jdk1.7.0/"
	JAVA_BIN="/media/Data2/Dev/Libs/java/bin"
	#JAVA_BIN="/media/Data2/Dev/Libs/JDK/jdk1.7.0/bin"
	GRAILS_HOME="/media/Data2/Dev/Libs/grails"
	GRAILS_BIN="/media/Data2/Dev/Libs/grails/bin"
	M2_HOME="/media/Data2/Dev/Libs/maven"
	M2="/media/Data2/Dev/Libs/maven/bin"
	EASYANT_HOME=/media/Data2/Dev/Libs/easy-ant/
	PATH="/media/Data2/Dev/Libs/ant/bin:/media/Data2/Dev/Libs/groovy/bin:/media/Data2/Dev/Libs/java/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/media/Data2/Dev/Libs/grails/bin:/media/Data2/Dev/Libs/maven/bin:/media/Data2/Dev/Libs/easy-ant/"

#### fstab
sudo kate /etc/fstab
pour connaitre l'uuid:
	ls -l /dev/disk/by-uuid/
pour changer l'uuid:
	sudo tune2fs -U "a7f4b594-2257-4a72-86cb-1b4cf4e338ba" /dev/sda5     ou sdb5
le mieux est, apres une nouvelle install, d'aller changer l'uuid du disque ayant été formaté dans le fichier fstab de l'ancienne install

	# /etc/fstab: static file system information.
	#
	# Use 'blkid' to print the universally unique identifier for a
	# device; this may be used with UUID= as a more robust way to name devices
	# that works even if disks are added and removed. See fstab(5).
	#
	# <file system> <mount point>   <type>  <options>       <dump>  <pass>
	# / was on /dev/sda7 during installation
	UUID=29bb61ce-cb57-4245-8b42-fbd16e259859 /               ext4    errors=remount-ro 0       1
	# /home was on /dev/sda6 during installation
	UUID=e239feee-61b9-4763-98ad-84709da676a0 /home           ext4    defaults        0       2
	# swap was on /dev/sda5 during installation
	UUID=0ee86600-901a-4cdd-8460-ad03866c3ef0 none            swap    sw              0       0
	# swap was on /dev/sdb6 during installation
	UUID=bc75e292-49ac-408e-af15-253d8ae890d7 none            swap    sw              0       0
	# /media/Data was on /dev/sda1 during installation
	UUID=085680D55680C4C2 /media/Data     ntfs    auto,users,uid=1000,exec,gid=1000,permissions 0 2
	# /media/Data2 was on /dev/sdc1 during installation
	UUID=DE12B7D312B7AF41 /media/Data2    ntfs    auto,users,uid=1000,exec,gid=1000,permissions 0 2
	# /media/Data3 was on /dev/sdb2 during installation
	UUID=142610FF36BBCF70 /media/Data3    ntfs    auto,users,uid=1000,exec,gid=1000,permissions 0 2
	# /media/Linux2 was on /dev/sdb5 during installation
	UUID=a7537310-5b6e-4bb3-bfa3-23b2d0f3f24c /media/Linux2    ext4    errors=remount-ro 0       2

#### xbindkeysrc
A aprtir de Ubuntu 8.10 (Intrepid Ibex) btnx ne fonctionne plus...
Donc il faut installer 
sudo apt-get install xbindkeys xbindkeys-config xvkbd

sudo kate /home/francois/.xbindkeysrc

	#CTRL+W
	"/usr/bin/xvkbd -xsendevent -text "\[Control_L]\[w]""
	   b:10
	#ALT+F4 requires -xtest instead of -xsendevent (maybe because intercepted by kenel ???)
	#ALT+F4
	"/usr/bin/xvkbd -xtest -text "\[Alt]\[F4]""
	  m:0x0 + b:14

Lancer XBindKeys automatiquement: sous Gnome, ajoutez xbindkeys dans Système/Préférences/Sessions


#### KDE Desktop

kate /home/francois/.config/user-dirs.dirs ou System settings -> account details -> paths	

	# This file is written by xdg-user-dirs-update
	# If you want to change or add directories, just edit the line you're
	# interested in. All local changes will be retained on the next run
	# Format is XDG_xxx_DIR="$HOME/yyy", where yyy is a shell-escaped
	# homedir-relative path, or XDG_xxx_DIR="/yyy", where /yyy is an
	# absolute path. No other format is supported.
	# 
	XDG_DESKTOP_DIR="/media/Data/Dropbox/Desktop"
	XDG_DOWNLOAD_DIR="/media/Data2/Downloads/"
	XDG_TEMPLATES_DIR="$HOME/Templates"
	XDG_PUBLICSHARE_DIR="$HOME/Public"
	XDG_DOCUMENTS_DIR="$HOME/Documents"
	XDG_MUSIC_DIR="/media/Data2/MP3"
	XDG_PICTURES_DIR="/media/Data2/Photos-Video"
	XDG_VIDEOS_DIR="/media/Data2/Films/"

#### SSH on the Client

générer ses clefs, privées & publiques:
ssh-keygen -t rsa  
(ou ssh-keygen -t dsa , selon l'algo désiré)

Fichier de log de sshd:
less /var/log/auth.log

Pour réutiliser une connection ssh existante (et donc accélérer les connections distantes):
sudo kate /etc/ssh/ssh_config

Host *
    ControlMaster auto 
    ControlPath /tmp/%r@%h:%p

#### SSH on the Server

sudo apt-get install openssh-server
sudo kate /etc/ssh/sshd_config  => desactiver l'auth par password en mettant:  PasswordAuthentication no   (OBLIGATOIRE car c'est YES par defaut !!!)
sudo service ssh restart


Pour ajouter la clef publique de qq1 (DELL-E6500 par exemple) comme 'autorisée':
cat id_rsa-DELL-E6500.pub >> ~/.ssh/authorized_keys

#### Unison
Pour avoir la completion auto des profiles Unison:    kate /etc/bash_completion.d/unison

see
* https://bugs.launchpad.net/ubuntu/+source/unison/+bug/1243031
* http://info.comodo.priv.at/oldblog/articles/unison_completion/

cat /etc/bash_completion.d/unison

	# unison bash completion
	# Copyright 2007-2008 gregor herrmann <gregor+debian@comodo.priv.at>
	# License: GNU GPL v2
	have unison &&
	_unison()
	{
	       local cur profiles
	   
	        [ -r $HOME/.unison ] || return 0
	
	        COMPREPLY=()
	        cur=${COMP_WORDS[COMP_CWORD]}
	        profiles=$(cd $HOME/.unison/; ls *.prf | sed -e 's/\.prf//'g)
	
	        if [ $COMP_CWORD -eq 1 ]; then
	                `COMPREPLY=( $(compgen -o filenames -W "$profiles" $cur) )
	        fi
	
	return 0
	}
	[ "$have" ] && complete -F _unison unison

unison ssh://192.168.0.3//media/Data/App /media/Data/App -force /media/Data/App 
unison -force /media/Data/Backups /media/Data/Backups ssh://192.168.0.3//media/Data/Backups     -perms 0


#### Imprimante, scripts de scan

http://hplipopensource.com => en fait il suffit d'installer le package hplip-gui car hplip est de base dans Ubuntu
* lancer hp-setup

* hp-scan -p officejet_6500_e709n
* hp-scan -ldebug
* hp-scan -p officejet_6500_e709n --adf --size=a4 --res=300 --mode=gray --output=/media/Data/Dropbox/Scans/scan.pdf
 
Attention, pour imprimer sans marges avec HP 6500 et Linux, format A4 borderless:
Only drawback is that the driver for the \"A4 Borderless\" page size does not detect when you print duplex (it is not possible to print duplex and borderless) so you loose the last lines on the page.

#### CPU
Verifier que le CPU change bien de vitesse en fonction de la charge:
watch grep \"cpu MHz\" /proc/cpuinfo

#### Warning !
Si erreur de X au chargement de KDE, effacer le .dmrc dans le repertoire /home/$user créé par une autre version de Ubuntu (sans doutes bootée récemment)

#### How to merge 2 pdf with odd and even pages
…with no scripting required.  You’ll need the pdftk package though.  Say you’ve got a PDF file that has a two-sided layout and you want to trim the pages.  You could do this with pdfnup — however, your file may cut off from the even pages what it adds to the odd ones.  What now?  The solution is simple:

1. Use pdftk to split the file in even and odd pages seperately:

pdftk in.pdf cat 1-endeven output out.even.pdf
pdftk in.pdf cat 1-endodd output out.odd.pdf

2. Now would be the time to apply some pdfnup trimming magic to the two new files.

3. Use pdftk to burst these two files into single pages:

pdftk out.odd.pdf burst output %04d_A_tomerge.pdf
pdftk out.even.pdf burst output %04d_B_tomerge.pdf

4. Use pdftk to merge the pages back into one file, e.g.:

pdftk *_tomerge.pdf cat output out.pdf

The important point here lies in step 3 when appending A or B to the odd and even page file names, because this allows glob sorting the pages like 0001_A.pdf 0001_B.pdf 0002_A.pdf 0002_B.pdf and so on.  I can’t believe I started to write a script before I realized how to solve this the simple way… 

#### How to reverse a PDF:
Assume in.pdf has 20 pages
pdftk in.pdf cat 20-1 output out.pdf
