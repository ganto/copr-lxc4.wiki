## First time initialization

Add management user account to `lxd` group:
```
# usermod -a -G lxd <user>
```
Set sub{u,g}id range for containerized root user. For more information see `man (5) subuid`.
```
# echo "root:1000000:65536" >> /etc/subuid
# echo "root:1000000:65536" >> /etc/subgid
```
Enable and start lxd:
```
# systemctl enable lxd && systemctl start lxd
```
To properly work with SELinux the default unix socket for LXD is redefined via `LXD_SOCKET` environment variable. It is automatically set when logging in therefore you have to re-login or source the profile before you can access lxd:
```
# source /etc/profile 
```
Run the daemon initialization:
```
# lxd init
```

## Start your first container

List available default images:
```
$ lxc image list images:
```
Start your first container:
```
$ lxc launch images:fedora/32
```
