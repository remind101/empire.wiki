### 1. Set DOCKER_TLS in boot2docker VM

```console
# ssh to boot2docker from host machine (OSX)
boot2docker up
boot2docker ssh

# add DOCKER_TLS=no
sudo vi /var/lib/boot2docker/profile # should only contain DOCKER_TLS=no

# exit from boot2docker vm
exit

# restart the boot2docker vm
boot2docker restart
```
### 2. Set the docker environment variables on the host machine
```console
eval "$(boot2docker shellinit)"
```