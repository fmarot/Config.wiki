# Softs to install

On a new windows computer:

* set one as admin user

Then install (with chocolatey):
* chocolatey
* winmerge
* notepadpp
* 7 zip
* alt drag
** high dpi problems: https://github.com/stefansundin/altdrag/issues/7
* meld
* QTTabBar
* vlc
* sdkman
* server plantuml
* Eclipse (not with Chocolatey)
* git freshbing


# Partition
Pour supprimer les partitions à l'install de Windows (Vista)
At the first setup screen (Language, Keyboard, etc.) press SHIFT+F10. This will open a command prompt window.
Enter the following diskpart commands to create a partition.

- Diskpart
- List disk
(this command is important. It will show you what disk drives you have. Most likely your hard drive will be will be Disk 0,
but you need to check it first.)

- select disk 0
- clean
- create partition primary size=60000
(this creates a partition 60GB in size, or change the value to any number you want. If you want to use the whole hard drive, just leave off the size=number)

- select partition 1
- active
- format fs=ntfs quick

Type Exit to leave Diskpart. Type Exit to close the command prompt.

# Softs
install all utilities at once using [Boxstarter](http://boxstarter.org)

http://boxstarter.org/package/nr/url?https://gist.githubusercontent.com/fmarot/42812167d6eaeb5c3f33/raw/5d1669085a7601285225b16bc440379566e68791/gistfile1.txt


# Utilities
Link shell extension ==> enable to create symlinks directly from explorer