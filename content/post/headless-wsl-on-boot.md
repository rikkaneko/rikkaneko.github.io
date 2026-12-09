---
date: '2026-12-09T10:49:33+08:00'
draft: false
title: 'Headless WSL on Boot'
---

Recently, I am working on new AI data pipeline to extract business insight. Due to company's data privacy policy, I cannot use external AI service nor rent hardware from outside. Luckily, there are a 16 cores Windows workstation with 64GB RAM and 1T SSD storage. With [WSL](https://wiki.archlinux.org/title/Install_Arch_Linux_on_WSL), I can run and test the pipeline in a Arch Linux environment. 

I will skip the WSL installation part as it is very straight forwarding. 

## Important notes on Linux Kernel

> Do not install any packages related to Linux kernel headers, images and drivers from distro's package repositories.

By default, WSL2 boots all installed distributions from a single, shared custom Linux kernel made by Microsoft, which is managed by Windows with respective kernel modules and headers. If nvidia drivers is installed in the host, nvidia libraries, like `cuda`, `d3d12` and `nvcuvid`, are available under `/usr/lib/wsl/lib`. Use these libraries to access the host's NVIDIA GPU instead.

### Default mount with default WSL

```
Filesystem      Size  Used Avail Use% Mounted on
none             25G     0   25G   0% /usr/lib/modules/6.18.58.1-microsoft-standard-WSL2
/dev/sdb         97M   97M     0 100% /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2
none             25G  4.0K   25G   1% /mnt/wsl
drivers         931G  112G  819G  12% /usr/lib/wsl/drivers
/dev/sdd       1007G  953M  955G   1% /
none             25G   18M   25G   1% /mnt/wslg
none             25G     0   25G   0% /usr/lib/wsl/lib
rootfs           25G  3.4M   25G   1% /init
none             25G     0   25G   0% /dev
none             25G  508K   25G   1% /run
none             25G     0   25G   0% /run/lock
none             25G     0   25G   0% /run/shm
none             25G   80K   25G   1% /mnt/wslg/versions.txt
none             25G   80K   25G   1% /mnt/wslg/doc
C:\             931G  112G  819G  12% /mnt/c
```

### Files in `/usr/lib/wsl/lib` with host nvidia drivers

```
libcuda.so*            libd3d12.so*      libnvcuvid.so.1*        libnvidia-gpucomp.so*            libnvidia-opticalflow.so*    libnvwgf2umx.so*
libcuda.so.1*          libd3d12core.so*  libnvdxdlkernels.so*    libnvidia-gpucomp.so.610.57.01@  libnvidia-opticalflow.so.1*  nvidia-ngx-updater*
libcuda.so.1.1*        libdxcore.so*     libnvidia-encode.so*    libnvidia-ml.so.1*               libnvoptix.so.1*             nvidia-smi*
libcudadebugger.so.1*  libnvcuvid.so*    libnvidia-encode.so.1*  libnvidia-ngx.so.1*              libnvoptix_loader.so.1@
```

## Allow inbound connection to WSL2 instance

WSL2 utilizes the network stack from Hyper-V. Therefore, we have to configure both Windows host firewall and the Hyper-V firewall to configure ingress traffic.  

In Windows 10, WSL2 only supports the default NAT mode, where WSL2 instance run on a private virtual subnet (`172.x.x.x`). In this case, you need to create port forwarding rule to forward ingress traffic to the WSL2 guest IP.  

Starting from Windows 11 22H2 and higher, WSL2 supports [mirrored mode networking](https://learn.microsoft.com/en-us/windows/wsl/networking#mirrored-mode-networking) to mirror host network interface directly with the guest. As the result, WSL2 can listen on host's LAN IP without port forwarding.

### 1. Configuring WSL server

Create this file at `%UserProfile%\.wslconfig`. Restart WSL server by `wsl --shutdown` after saved.

```ini
[wsl2]
networkingMode=mirrored
```

### 2. Update Windows firewall

Mirrored traffic is filtered by both the Windows host firewall and the Hyper-V firewall. Note that `{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}` is the fixed `VMCreatorID` used by WSL.

Here I use `ssh` service as an ingress example here. If you have already ran OpenSSH service in the host, pick another port number.  

Run the following commands in an **elevated** PowerShell session:

```powershell
New-NetFirewallHyperVRule -Name "WSL-SSH-Inbound" -DisplayName "WSL Inbound" -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -Protocol TCP -LocalPorts 22
New-NetFirewallRule -DisplayName "WSL SSH Inbound (Host)" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow
```

Then you may access the service inside WSL through the host's WAN IP.

## Start WSL2 automatically on Windows Boot

WSL does not start automatically by default. You may use **Windows Task Schedular** to launch the WSL instance in the background.  

`<wsl-distro-name>` use below can be found using `wsl -l -q`.  

If you create a new user in WSL, use its name as `<wsl-user>`, or otherwise, use `root`.

### Create a startup task in Task Schedular (GUI)

Run `taskschd.msc` from the start menu. Note that WSL must be ran with your own user identity.

Click `Create Task` (Not `Create Basic Task`) with the following parameter:

| Task | |
|-|-|
| Name | `WSL-Boot` |
| User account | `<you-windows-user-id>` |
| (General) Run whether user is logged on or not | `Checked` |
| Trigger | Begin the task `At startup` with delay the task for `5 minutes` |
| Action | Start a program `wsl.exe` with argument `-d <wsl-distro-name> -u <wsl-user> -e sleep infinity` |
| (Settings) Stop the task if it runs longer | `Unchecked` |

### Create a startup task in Task Schedular (CLI)

You may use this command to create the auto boot task quickly.

```powershell
schtasks /create /tn "WSL-Boot" /tr "wsl.exe -d <wsl-distro-name> -u <wsl-user> -e sleep infinity" /sc onlogon /f
```

However, it doesn't have a built-in delay parameter for `/SC ONLOGON`. You still need to change this settings using Task Schedular (GUI).