# Installation Instructions

Steps to run LXC 4.x:

* Enable this COPR repository (currently supported on Fedora 31/32/33/Rawhide):
```
# dnf copr enable ganto/lxc4
```
* Install LXC:
```
# dnf install lxc
```
* If you already have LXC installed from the Fedora repository run:
```
# dnf update lxc
```
> **IMPORTANT**
> 
> This will replace your lxc packages in case you had previously installed them from the official Fedora repositories. However, the release numbers of the COPR packages are chosen in way, that the official lxc packages should again replace the COPR packages once provided by Fedora.

* Install LXD:
```
# dnf install lxd
```

