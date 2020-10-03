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
To properly work with SELinux the default unix socket for LXD is automatically relocated on Fedora via `LXD_SOCKET` environment variable. This variable is automatically exported to a shell session when logging in therefore you have to re-login or source the profile before lxd can be accessed:
```
# source /etc/profile 
```
Run the daemon initialization (see [LXD: Initial Configuration](https://linuxcontainers.org/lxd/getting-started-cli/#initial-configuration) for more information):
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
