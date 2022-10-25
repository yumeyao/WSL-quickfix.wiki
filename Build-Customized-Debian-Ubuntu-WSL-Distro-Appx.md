If you want old versions of Debian/Ubuntu, or multiple versions of Debian, you have to build a distro by yourself. There're other ways doing so by directly using the wsl CLIs but packing with Appx is always an option.

https://salsa.debian.org/debian/WSL

Basically, it's a WSL launcher bundled with scripts to help make a Debian distro. You first prepare a install.tar.gz, then build the launcher exe and pack them together into Windows-Appx, that's done. (Signing with a certificate is required for installation, which is not covered by this document).

## Preparing install.tar.gz

create-targz.sh

### debootstrap vs cdebootstrap
* Despite the command line syntax difference, the former is written in shell, the latter is written in C(hence **c**`debootstrap`).
* Actually, the real difference is `cdebootstrap` failed to build a ubuntu 14.04 LTS image but `debootstratp` did it for me.

### terminal color fix
Add `|*-256color` to /etc/skel/.bashrc
```
# set a fancy prompt (non-color, unless we know we "want" color)
case "$TERM" in
    xterm-color|*-256color) color_prompt=yes;;
esac
```

### upstart fix (Ubuntu 14.04 and earlier only)
https://github.com/yumeyao/WSL-quickfix/issues/4

### wslu.deb and ubuntu-wsl.deb
use `dpkg-repack` to repack them on Ubuntu 16.04 WSL. `wslu` requires `bc` as `Depends`, so specify `--include=bc` in `debootstrap` command line, then `dpkg -i` them.

## Launcher and Appx packaging
Remember to modify executable filename, and package name, to not conflict with others.