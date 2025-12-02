# Common

## Revert to X11 form wayland

### How to Check if the Current Session is using wayland

```bash
$ echo $XDG_SESSION_TYPE

# The result would one of the two:
wayland
x11
```

### Disable wayland

> Open GDM(GNOME Display Manager)
> ```bash
> $ sudo vi /etc/gdm3/custom.conf
> ```
> 
> Find the line below:
> ```bash
> #WaylandEnable=false
> ```
> 
> Uncomment the line and Save as:
> ```bash
> WaylandEnable=false
> ```
> Reboot

<br>

# Troubleshooting

## Black screen after suspend

```
$ sudo systemctl stop nvidia-suspend.service
$ sudo systemctl stop nvidia-hibernate.service
$ sudo systemctl stop nvidia-resume.service

$ sudo systemctl disable nvidia-suspend.service
$ sudo systemctl disable nvidia-hibernate.service
$ sudo systemctl disable nvidia-resume.service

$ sudo mv /lib/systemd/system-sleep/nvidia ~/nvidia.bak
```

_Reference : https://askubuntu.com/questions/1032633/screen-remains-blank-after-wake-up-from-suspend_