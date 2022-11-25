Welcome to the gentoo_help wiki!

```shell
emerge -av sudo
emerge -av tmux

flaggie app-misc/tmux +vim-syntax

usermod -aG wheel,users,video,audio violet
# confirm changes
groups violet

visudo
# comment out the line: %wheel ALL=(ALL:ALL) ALL

# now that you're in the live environment, update the entire system.
# run this command as soon as you get in and at least once per week.
# sync with portage.
emaint sync --all
# run the update
# a: ask
# v: verbose: print GNU info errors, show USE flags used for each package (when pretending)
# u: update to the best vers available, which may not always be the highest version number due to masking fror testing and dev.
# D: deep - consider the entire dependency tree of packages, instead of checking only the immediate dependencies of the packages.
# N: newuse, include installed packages where USE flags have changed since compilation.
# world: `selected-packages` contains the user-selected "world" packages that are listed in /var/lib/portage/world, while `selected-sets` contains the nested sets that may be listed in /var/lib/portage/world_sets.
emerge -avuDN @world

```

find out what use flag descriptions are available for a given package:

* equery u PACKAGE_NAME

whenever you want to install a package, always google something like "gentoo xfce4" - there will almost always be a wiki that will explain, tips, etc. the command will often be something like: `emerge -av app-misc/autokey-gtk` and could have been searched for using `equery autokey`.

flaggie: if you run a command such as `flaggie +gtk` it will set global flags, which are set in `/etc/portage/make.conf`

installed packages:
* firefox-bin
* cpuflags
* cpuid2cpuflags
* redshift
* alsa-plugins
* xdg-portal
* xdg-desktop-portal
* xdg-desktop-portal-gtk
* discord-bin
* app-misc/autokey-gtk
