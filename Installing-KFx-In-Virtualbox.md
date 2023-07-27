# Installing KF/x in VirtualBox

This guide will walk through installation of:

- VirtualBox on Linux, Windows, and MacOS
- Ubuntu 22.04.2 LTS in a new VirtualBox VM
- KF/x on 22.04.2 LTS in the VirtualBox VM

As of last update, the VirtualBox versions used in this tutorial are:

- Windows: 7.0.6
- Linux: 7.0.10
- MacOS: 7.0.10

Select your host operating system from the [table of contents](#table-of-contents).

## Table of Contents

<!-- TODO: Accessibility concerns with pasted images -- add alt text! -->

- [Installing KF/x in VirtualBox](#installing-kfx-in-virtualbox)
	- [Table of Contents](#table-of-contents)
	- [Windows Host](#windows-host)
		- [Install VirtualBox (Windows)](#install-virtualbox-windows)
		- [Create a Ubuntu 22.04 Virtual Machine (Windows)](#create-a-ubuntu-2204-virtual-machine-windows)
			- [Download Ubuntu 22.04.2 LTS](#download-ubuntu-22042-lts)
			- [Ensure VBoxManage.exe Works](#ensure-vboxmanageexe-works)
			- [Add VirtualBox to $PATH](#add-virtualbox-to-path)
			- [Create and Configure Ubuntu 22.04.2 LTS Virtual Machine](#create-and-configure-ubuntu-22042-lts-virtual-machine)
		- [Install Ubuntu 22.04.2 (Windows Host)](#install-ubuntu-22042-windows-host)
		- [Installing KF/x (Windows Host)](#installing-kfx-windows-host)
	- [Linux Host](#linux-host)
		- [Install VirtualBox (Linux)](#install-virtualbox-linux)
		- [Create a Ubuntu 22.04 Virtual Machine (Linux)](#create-a-ubuntu-2204-virtual-machine-linux)
			- [Download Ubuntu 22.04.2 LTS](#download-ubuntu-22042-lts-1)
			- [Ensure VBoxManage Works](#ensure-vboxmanage-works)
			- [Create and Configure Ubuntu 22.04.2 LTS Virtual Machine](#create-and-configure-ubuntu-22042-lts-virtual-machine-1)
		- [Install Ubuntu 22.04.2 (Linux Host)](#install-ubuntu-22042-linux-host)
		- [Installing KF/x](#installing-kfx)
	- [MacOS Host](#macos-host)
		- [Install VirtualBox (MacOS)](#install-virtualbox-macos)
		- [Create a Ubuntu 22.04 Virtual Machine (MacOS)](#create-a-ubuntu-2204-virtual-machine-macos)
			- [Download Ubuntu 22.04.2 LTS](#download-ubuntu-22042-lts-2)
			- [Ensure VBoxManage Works](#ensure-vboxmanage-works-1)
			- [Create and Configure Ubuntu 22.04.2 LTS Virtual Machine](#create-and-configure-ubuntu-22042-lts-virtual-machine-2)
		- [Install Ubuntu 22.04.2 (MacOS Host)](#install-ubuntu-22042-macos-host)
		- [Installing KF/x](#installing-kfx-1)


## Windows Host

This section walks through installation of Ubuntu in a VM and installation of KF/x on
Ubuntu in that VM for Windows host machines.

### Install VirtualBox (Windows)


After downloading, run the `VirtualBox-X.X.X-XXXXXX-Win.exe` installer. Click *Next* on
the first page.

![](./images/Pasted%20image%2020230215141117.png)

On the next page, accept the defaults by clicking *Next*.

![](./images/Pasted%20image%2020230215141210.png)

On the next page, accept the warning by clicking *Yes*.

![](./images/Pasted%20image%2020230215141238.png)

On the next page, accept the missing dependencies warning by clicking *Yes*. The Python
bindings are not required to use VirtualBox.

![](./images/Pasted%20image%2020230215141339.png)

On the next page, click *Install* to begin installation. Click *Yes* on any UAC prompts
that may appear.

![](./images/Pasted%20image%2020230215141405.png)

After installation, select *Finish* to complete installation. Leave the
*Start Oracle VM VirtualBox 7.0.6 after installation* option selected, or by pressing the
*Windows* button (or by pressing the *Windows* key on your keyboard) and typing
*Oracle VM VirtualBox*. You should see the *Oracle VM VirtualBox Manager* window. If so, you
have installed VirtualBox successfully.

![](./images/Pasted%20image%2020230215141608.png)

### Create a Ubuntu 22.04 Virtual Machine (Windows)

#### Download Ubuntu 22.04.2 LTS

First, download the [Ubuntu 22.04.2 LTS operating system image](https://releases.ubuntu.com/22.04/ubuntu-22.04.2-live-server-amd64.iso)
from Canonical [here](https://releases.ubuntu.com/22.04/). We highly recommend using the
*Server* image, and the documentation below uses that image. This tutorial will assume
the image has been downloaded to `~\Downloads\ubuntu-22.04.2-live-server-amd64.iso`.

#### Ensure VBoxManage.exe Works

Open a PowerShell terminal by pressing the *Windows* button (or by pressing the *Windows*
key on your keyboard) and typing *PowerShell*. Run the `VBoxManage.exe` program by typing:

```powershell
PS > & 'C:\Program Files\Oracle\VirtualBox\VBoxManage.exe' --help
```

The help menu for `VBoxmanage.exe` should display, containing a large number of options. 

#### Add VirtualBox to $PATH

For convenience, the rest of this tutorial will assume `VBoxManage.exe` is added to the
`$env:PATH` variable by running the command below. If you wish to skip this, you may
continue to run commands using the full path as shown above, but adding `VBoxManage.exe`
is *highly* recommended.

```powershell
PS > $env:PATH += ";C:\Program Files\Oracle\VirtualBox"
PS > vboxmanage --help
<... Same help message as above will display here ...>
```

#### Create and Configure Ubuntu 22.04.2 LTS Virtual Machine

First, create the Virtual Machine and register it with VirtualBox.

```powershell
PS > vboxmanage createvm --name Kfx-Ubuntu-22.04 --register
```

Now, we will set up our VM. There are many settings here, most of which do not need
modification. Some settings may be adjusted depending on your hardware, however:

- `--memory` - `4096` MB is a *minimum* and you should increase this value to `8192` or
  `16384` if you have enough RAM available.
- `--cpus` - `2` CPUs is a *minimum* and you should increase this value as much as
  possible.

To understand the remaining settings, you can consult the
[documentation](https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/vboxmanage-modifyvm.html).

```powershell
PS > vboxmanage modifyvm Kfx-Ubuntu-22.04 `
	--ostype Ubuntu_64 `
	--memory 4096 `
	--cpus 2 `
	--pagefusion off `
	--vram 33 `
	--cpuexecutioncap 100 `
	--hpet off `
	--cpu-profile host `
	--chipset piix3 `
	--firmware bios `
	--pae off `
	--longmode on `
	--triplefaultreset off `
	--apic on `
	--x2apic on `
	--hwvirtex on `
	--boot1 disk `
	--boot2 dvd `
	--boot3 none `
	--boot4 none `
	--acpi on `
	--ioapic on `
	--biosapic apic `
	--biossystemtimeoffset 0 `
	--rtcuseutc on `
	--nestedpaging on `
	--largepages on `
	--vtxvpid on `
	--paravirtprovider kvm `
	--graphicscontroller vmsvga `
	--teleporter off `
	--tracing-enabled off `
	--autostart-enabled off `
	--nic1 nat `
	--nictype1 82540EM `
	--cableconnected1 on
```

Our machine needs a hard drive. We will create a virtual disk in a location with
sufficient storage, and attach both the virtual disk and our Ubuntu 22.04.2 ISO to the
VM. The created disk will be 128GB in size, enough to store at least one Windows image.
If size is very constrained, use `98304`, or 96GB instead.

**Note**: Be sure to change:

- The path to your downloaded ISO file, if it is different
- The path to the `.vdi` file you are about to create and use, if you would like to
  place it elsewhere (for example, an alternate drive)

We will first create a directory in the location we wish to create a Virtual Hard Disk.
You may put this location anywhere, even a removable drive, but we default to the
directory VirtualBox uses.

```powershell
PS > vboxmanage createhd --filename "~/VirtualBox VMs/Kfx-Ubuntu-22.04.vdi" `
    --size 131072
PS > vboxmanage storagectl Kfx-Ubuntu-22.04 --add sata --controller IntelAHCI `
    --name "SATA"
PS > vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 0 --device 0 `
    --type hdd --medium "~/VirtualBox VMs/Kfx-Ubuntu-22.04.vdi"
PS > vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 1 --device 0 `
    --type dvddrive --medium "~/Downloads/ubuntu-22.04.2-live-server-amd64.iso"
```

You should now have a fully configured VM ready to install Ubuntu 22.04.2.

### Install Ubuntu 22.04.2 (Windows Host)

**Note**: This section of the tutorial assumes that you are *disconnected* from the
Intel VPN. If you are connected, disconnect now using the VPN GUI.

<!--
### Installation Failures

If at any point you see the screen below indicating a *problem completing the installation*, we suggest deleting the `.vdi` file created above and starting over completely. The most likely scenario is a mistyped command. Ensure also 

![](./images/Pasted%20image%2020230215153115.png)
-->

With our VM created and configured, we can now set up Ubuntu 22.04.2. Run the command
below to start the VM. A VirtualBox GUI window should appear with the machine video
output soon after running the command.

```powershell
PS > vboxmanage startvm Kfx-Ubuntu-22.04
```

After booting, the machine should open to the Ubuntu 22.04.2 installer. At the language
select screen, select English by pressing Enter.

![](./images/Pasted%20image%2020230215151835.png)

On the next screen, press the Up Arrow to select *Update to the new installer*, then press
Enter to confirm. You should see a brief download screen followed by the installer
restarting.

![](./images/Pasted%20image%2020230215152342.png)

The default keyboard configuration is almost certainly correct. Press Enter to continue.

![](./images/Pasted%20image%2020230215152418.png)

Select *Ubuntu Server* as the type of install, and press Space to accept
*Search for third-party drivers* then press Enter to continue.

![](./images/Pasted%20image%2020230215160412.png)

Accept the automatically detected network configuration. This is the NAT network we
attached earlier.

![](./images/Pasted%20image%2020230215164628.png)

On the screen to *Configure proxy*, do not enter a proxy address. We will configure
proxy addresses as needed for certain commands later.

![](./images/Pasted%20image%2020230215152558.png)

Accept the default *Ubuntu archive mirror* by pressing Enter.

![](./images/Pasted%20image%2020230215152735.png)

On the next page, *Guided storage configuration*, press Tab until the *Done* option is
highlighted, then press Enter to accept the default configuration.

![](./images/Pasted%20image%2020230215152906.png)

The installer will then present a summary of the disk changes. Press Enter to accept.

![](./images/Pasted%20image%2020230215152936.png)

A confirmation dialog will appear. Press the down arrow key to highlight *Continue*,
then Enter to accept.

![](./images/Pasted%20image%2020230215153013.png)

Next, set a name, hostname, username, and password. These can all be any value you
choose, but make sure to remember them.

![](./images/Pasted%20image%2020230215164803.png)

Do not enable Ubuntu Pro, it is not free for commercial use.

![](./images/Pasted%20image%2020230215164913.png)

Next, on the *SSH setup* page, select *Install OpenSSH server* by pressing the space button
with the menu option selected. You may wish to import your public SSH keys from GitHub
as well by selecting *from Github* under the *Import SSH identity* dropdown by selecting the
dropdown with the space button. Finally, select *Allow password authentication over SSH* if
you did not import your SSH key from GitHub (you may wish to enable this anyway if you
are not on a public network).

![](./images/Pasted%20image%2020230215164935.png)

You should see a confirmation dialog informing you your SSH public keys have been
fetched. Press Enter to confirm.

![](./images/Pasted%20image%2020230215165046.png)

There are most likely no third-party drivers. Press Enter to continue when the installer
informs you of this.

![](./images/Pasted%20image%2020230215165117.png)

No featured snaps are needed. Press Tab, then Enter to proceed.

![](./images/Pasted%20image%2020230215165153.png)

The install process will now proceed until it is complete. When it is, you will be
presented with an option to reboot. Press Enter to begin the reboot process.

![](./images/Pasted%20image%2020230215165711.png)

You will most likely be presented with an error *Failed unmounting /cdrom*. This is OK, we
will run a command below to shut down the VM and remove the drive. Do not press Enter.

![](./images/Pasted%20image%2020230216090235.png)

In your terminal, run the commands below to power down the VM and remove the ISO drive.

```powershell
PS > vboxmanage controlvm Kfx-Ubuntu-22.04 poweroff
PS > vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 1 --device 0 `
    --type dvddrive --medium none
```

Ubuntu set up is now complete. We will test the installation by powering up the VM first:

```powershell
PS > vboxmanage startvm Kfx-Ubuntu-22.04
```

The VM should boot, and soon after you will see a login prompt like the one below:

![](./images/Pasted%20image%2020230216090630.png)

Log in by typing your username and password, then shut down the machine by running:

```sh
$ sudo shutdown now
```

After booting up, logging in, then shutting the VM down again, we will discover the name
of our Host-Only interface to attach it to our machine.

```powershell
PS > vboxmanage list hostonlyifs
```

You should see output similar to the output below.

```
Name:            VirtualBox Host-Only Ethernet Adapter
GUID:            6e8f7365-f167-4ba0-8705-c28dec796c5e
DHCP:            Disabled
IPAddress:       192.168.56.1
NetworkMask:     255.255.255.0
IPV6Address:     fe80::8921:e7bb:efa2:72e9
IPV6NetworkMaskPrefixLength: 64
HardwareAddress: 0a:00:27:00:00:3e
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter
```

If there is *no* output (that is, the list is empty), we need to create a Host-Only
network by running: 

```powershell
PS > vboxmanage hostonlyif create
```

Followed by:

```powershell
PS > vboxmanage list hostonlyifs
``` 

You will see some output of the form below, where the *Name* field is the important
information.

```
Name:            VirtualBox Host-Only Ethernet Adapter
GUID:            6e8f7365-f167-4ba0-8705-c28dec796c5e
DHCP:            Disabled
IPAddress:       192.168.56.1
NetworkMask:     255.255.255.0
IPV6Address:     fe80::8921:e7bb:efa2:72e9
IPV6NetworkMaskPrefixLength: 64
HardwareAddress: 0a:00:27:00:00:3e
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter

```

We then modify the VM again to attach our Host-Only interface.

```powershell
PS > vboxmanage modifyvm Kfx-Ubuntu-22.04 --nic2 hostonly `
    --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter" --nictype2 82540EM 
```

<!--Before booting our machine back up, we'll identify some information about the Host-Only network interface we have created. First, we'll discover its interface index.

```powershell
PS > $index = Get-NetAdapter | Where-Object {$_.InterfaceDescription -eq "VirtualBox Host-Only Ethernet Adapter"} | Select -Property ifIndex
PS > Get-NetIPAddress | Where-Object {$_.AddressFamily -eq "IPv4" -and $_.InterfaceIndex -eq $index}
```

You should see output similar to the output below.

```
IPAddress         : 192.168.56.1
InterfaceIndex    : 62
InterfaceAlias    : Ethernet 2
AddressFamily     : IPv4
Type              : Unicast
PrefixLength      : 24
PrefixOrigin      : Manual
SuffixOrigin      : Manual
AddressState      : Preferred
ValidLifetime     : Infinite ([TimeSpan]::MaxValue)
PreferredLifetime : Infinite ([TimeSpan]::MaxValue)
SkipAsSource      : False
PolicyStore       : ActiveStore
```
-->

After creating the Host-Only interface and attaching the NIC, we will boot our machine
back up.

```powershell
PS > vboxmanage startvm Kfx-Ubuntu-22.04
```

To use the Host-Only interface, we need to enable it in our VM. On the command line of
the VM, run:

```sh
sudo ip addr
```

You should see output similar to the below. Note that the interface names (the names
starting with `enp`) may be different, so make a note of them. The first name is the NAT
network interface, and should have an IP address assigned (in this case `10.0.2.15`).
The second is the Host-Only  network interface, and will likely not have an IP address
assigned.

![](./images/Pasted%20image%2020230216100831.png)

We will now use Netplan to configure networking for the VM. If you have not used it
before, feel free to take a look at the [netplan docs](https://netplan.io/reference/),
although for this tutorial you can simply copy the configurations provided. In the VM,
run `vim` to edit the configuration file. If you are not comfortable using `vim`, feel
free to use `nano` instead (`sudo nano /etc/netplan/99_config.yaml`).

```sh
$ sudo vim /etc/netplan/99_config.yaml
```

This will open the text editor. Type the following configuration. Note that indentation
characters are spaces. If the names of your network interfaces printed above are
different than those in this configuration file, be sure to substitute the values
displayed in your VM.

```yaml
network:
	version: 2
	renderer: networkd
	ethernets:
		enp0s3:
			dhcp4: true
		enp0s8:
			dhcp4: true
```

Save the file (`:x` in `vim` or `Ctrl+X, Y, Enter` in `nano`). Then run:

```sh
sudo netplan generate
sudo netplan apply
```

This will apply the new network configuration. Finally, shut down the VM.

```sh
sudo shutdown now
```

Now that we have our network interfaces configured, we can boot the machine in *headless*
mode to avoid needing GUI windows and connect via SSH instead. Boot up the machine in
headless mode.

```powershell
PS > vboxmanage startvm Kfx-Ubuntu-22.04 --type headless
```

**Note:** While running in headless mode, the VM can be shut down at any time by running:

```powershell
PS > vboxmanage controlvm Kfx-Ubuntu-22.04 poweroff
```

After booting the machine, we will determine the IP address of its Host-Only network
interface to allow us to connect via SSH.

```powershell
PS > $mac = vboxmanage showvminfo Kfx-Ubuntu-22.04 `
    | ?{$_ -Match "MAC:\s+(?<mac>[0-9A-F]+).*VirtualBox Host-Only Ethernet Adapter"} `
    | %{$matches["mac"]}
PS > vboxmanage dhcpserver findlease `
    --interface "VirtualBox Host-Only Ethernet Adapter" --mac-address $mac
```

After running these two commands, you should get output similar to the below.

```
IP Address:  192.168.56.105
MAC Address: 08:00:27:03:f9:81
State:       acked
Issued:      2023-02-16T18:24:23Z (1676571863)
Expire:      2023-02-16T18:34:23Z (1676572463)
TTL:         600 sec, currently 372 sec left
```

Now, you can SSH to this IP address:

```powershell
PS > ssh rhart@192.168.56.105
The authenticity of host '192.168.56.105 (192.168.56.105)' can't be established.
ECDSA key fingerprint is SHA256:x1i0Fp+FHryUZgVKxjMEW45XiWll/gWG1G+HojdYu6k.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.56.105' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-60-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Thu Feb 16 06:28:54 PM UTC 2023

  System load:  0.0                Processes:               170
  Usage of /:   10.6% of 61.71GB   Users logged in:         0
  Memory usage: 5%                 IPv4 address for enp0s3: 10.0.2.15
  Swap usage:   0%                 IPv4 address for enp0s8: 192.168.56.105


62 updates can be applied immediately.
To see these additional updates run: apt list --upgradable


Last login: Thu Feb 16 18:04:36 2023
rhart@kfx-ubuntu-2204:~$
```

We now have a working SSH-able VirtualBox VM! Next, we'll install KF/x Xen on it and
prepare the machine for fuzzing.

### Installing KF/x (Windows Host)

To install the Xen Hypervisor, first download the `kfx-bundle` deb package from
[the project releases tab](https://github.com/intel/applications.security.fuzzing.kernel-fuzzer-for-xen-project/releases).
This tutorial uses the `4.16.1-0.0.1-git-184b844` version, but you should download the
latest release. Because you need to be on the Intel VPN and authorized through SSO to
download releases from GitHub, you will need to download this release file from your web
browser to your host machine. After downloading, you can transfer the file to your guest
machine (*note*: this assumes the release was downloaded to the `~/Downloads` directory.
If your downloads are configured to go elsewhere, substitute the command appropriately).

```powershell
PS > cd Downloads
PS > sftp rhart@192.168.56.105
sftp> put kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
Uploading kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb to /home/rhart/kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb    100%   75MB 113.9MB/s   00:00
```

After transferring the package to your guest machine, return to your SSH window and run
the commands below. **Note**: If your host machine is currently connected to the Intel
VPN, you will need to add the options
`-o Acquire::http::Proxy="http://proxy-us.intel.com:911" -o Acquire::http::Proxy="http://proxy-us.intel.com:912"`
after `apt` in the install command.

```sh
chmod 777 ./kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb   
sudo apt install ./kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
```

You'll see output something like this:

```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Note, selecting 'kfx-bundle' instead of './kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb'
The following additional packages will be installed:
  genisoimage libasyncns0 libfdt1 libflac8 libfuse2 libjpeg-turbo8 libjpeg8 libogg0 libopus0  
  libpixman-1-0 libpulse0 libsndfile1 libvorbis0a libvorbisenc2 libx11-xcb1 libyajl2
Suggested packages:
  wodim cdrkit-doc opus-tools pulseaudio
The following NEW packages will be installed:
=> GRUB_TIMEOUT=30 seconds
=> GRUB_TIMEOUT_STYLE=menu
=> dom0 Memory:    1962 MB
=> dom0 CPU cores: 1 Cores
=> Xen Options: dom0_mem=1962M,max=1962M dom0_max_vcpus=1 hap_1gb=false hap_2mb=false loglvl=all guest_loglvl=all earlyprintk=xen vpmu=bts hpet=legacy-replacement iommu=no-sharept spec-ctrl=0 altp2m=1 xpti=0
=> Linux With Xen Options:  splash
!  If you need to make changes to these options,
!  edit /etc/default/grub.d/xen.cfg then run
!  'sudo update-grub' to update the GRUB configuration.
------------------------------------------
WARNING: GRUB_DEFAULT changed to boot into Xen by default
!         Edit /etc/default/grub.d/xen.cfg to avoid this warning.
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
dpkg: warning: version '/boot/xen.gz' has bad syntax: version number does not start with digit
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Warning: os-prober will not be executed to detect other bootable partitions.
Systems on them will not be added to the GRUB boot configuration.
Check GRUB_DISABLE_OS_PROBER documentation entry.
done
Created symlink /etc/systemd/system/multi-user.target.wants/xen-qemu-dom0-disk-backend.service → /usr/local/lib/systemd/system/xen-qemu-dom0-disk-backend.service.
Created symlink /etc/systemd/system/multi-user.target.wants/xen-init-dom0.service → /usr/local/lib/systemd/system/xen-init-dom0.service.
Created symlink /etc/systemd/system/multi-user.target.wants/xenconsoled.service → /usr/local/lib/systemd/system/xenconsoled.service.add xenfs to /etc/fstab
Detected system is not running on Xen, checking EPT support in /proc/cpuinfo...
Processing triggers for libc-bin (2.35-0ubuntu3.1) ...
Processing triggers for man-db (2.10.2-1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
```

Next, you will need to restart your machine to reboot into the Xen hypervisor. Run:

```sh
$ sudo reboot now
``` 

Ubuntu with Xen Hypervisor will now be the default boot option, and your machine should
boot into Xen after 30 seconds (if you would like, you can view the screen at boot time
by selecting the *Show* option in the *Oracle VM VirtualBox Manager* window to monitor the
progress, or you can simply wait until SSh connects). After approximately 3 minutes
(depending on the speed of your machine), you will be able to reconnect via SSH. 

To ensure you are running in the Xen hypervisor, run:

```sh
xen-detect
```

You should see:

```
Running in PV context on Xen V4.16.
```

This means we have successfully installed the Xen hypervisor!


## Linux Host

This section walks through installation of Ubuntu in a VM and installation of KF/x on
Ubuntu in that VM for Linux host machines. These instructions are tested on a Ubuntu
22.04 host machine as well as a Fedora 37 host machine, but should work with few
modifications on other distributions.

### Install VirtualBox (Linux)

The most up-to-date instructions for installing VirtualBox on various distributions of
Linux can be found on the [Linux Downloads
Page](https://www.virtualbox.org/wiki/Linux_Downloads). Follow the instructions for your
distribution to install VirtualBox and the VirtualBox kernel drivers.


### Create a Ubuntu 22.04 Virtual Machine (Linux)

#### Download Ubuntu 22.04.2 LTS

First, download the [Ubuntu 22.04.2 LTS operating system image](https://releases.ubuntu.com/22.04/ubuntu-22.04.2-live-server-amd64.iso)
from Canonical [here](https://releases.ubuntu.com/22.04/). We highly recommend using the
*Server* image, and the documentation below uses that image. This tutorial will assume
the image has been downloaded to `~/Downloads/ubuntu-22.04.2-live-server-amd64.iso`.

#### Ensure VBoxManage Works

Open a terminal and ensure the output of the command:

```sh
vboxmanage --version
```

matches the version you installed.

#### Create and Configure Ubuntu 22.04.2 LTS Virtual Machine

First, create the Virtual Machine and register it with VirtualBox.

```sh
vboxmanage createvm --name Kfx-Ubuntu-22.04 --register
```

Now, we will set up our VM. There are many settings here, most of which do not need
modification. Some settings may be adjusted depending on your hardware, however:

- `--memory` - `4096` MB is a *minimum* and you should increase this value to `8192` or
  `16384` if you have enough RAM available.
- `--cpus` - `2` CPUs is a *minimum* and you should increase this value as much as
  possible.

To understand the remaining settings, you can consult the
[documentation](https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/vboxmanage-modifyvm.html).

```sh
vboxmanage modifyvm Kfx-Ubuntu-22.04 \
	--ostype Ubuntu_64 \
	--memory 4096 \
	--cpus 2 \
	--pagefusion off \
	--vram 33 \
	--cpuexecutioncap 100 \
	--hpet off \
	--cpu-profile host \
	--chipset piix3 \
	--firmware bios \
	--pae off \
	--longmode on \
	--triplefaultreset off \
	--apic on \
	--x2apic on \
	--hwvirtex on \
	--boot1 disk \
	--boot2 dvd \
	--boot3 none \
	--boot4 none \
	--acpi on \
	--ioapic on \
	--biosapic apic \
	--biossystemtimeoffset 0 \
	--rtcuseutc on \
	--nestedpaging on \
	--largepages on \
	--vtxvpid on \
	--paravirtprovider kvm \
	--graphicscontroller vmsvga \
	--teleporter off \
	--tracing-enabled off \
	--autostart-enabled off \
	--nic1 nat \
	--nictype1 82540EM \
	--cableconnected1 on
```

Our machine needs a hard drive. We will create a virtual disk in a location with
sufficient storage, and attach both the virtual disk and our Ubuntu 22.04.2 ISO to the
VM. The created disk will be 128GB in size, enough to store at least one Linux image.
If size is very constrained, use `98304`, or 96GB instead.

**Note**: Be sure to change:

- The path to your downloaded ISO file, if it is different
- The path to the `.vdi` file you are about to create and use, if you would like to
  place it elsewhere (for example, an alternate drive)

We will first create a directory in the location we wish to create a Virtual Hard Disk.
You may put this location anywhere, even a removable drive, but we default to the
directory VirtualBox uses.

```sh
vboxmanage createhd --filename "~/VirtualBox VMs/Kfx-Ubuntu-22.04.vdi" \
    --size 131072
vboxmanage storagectl Kfx-Ubuntu-22.04 --add sata --controller IntelAHCI \
    --name "SATA"
vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 0 --device 0 \
    --type hdd --medium "~/VirtualBox VMs/Kfx-Ubuntu-22.04.vdi"
vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 1 --device 0 \
    --type dvddrive --medium "~/Downloads/ubuntu-22.04.2-live-server-amd64.iso"
```

You should now have a fully configured VM ready to install Ubuntu 22.04.2.

### Install Ubuntu 22.04.2 (Linux Host)

With our VM created and configured, we can now set up Ubuntu 22.04.2. Run the command
below to start the VM. A VirtualBox GUI window should appear with the machine video
output soon after running the command.

```sh
vboxmanage startvm Kfx-Ubuntu-22.04
```

After booting, the machine should open to the Ubuntu 22.04.2 installer. At the language
select screen, select English by pressing Enter.

![](./images/Pasted%20image%2020230215151835.png)

On the next screen, press the Up Arrow to select *Update to the new installer*, then press
Enter to confirm. You should see a brief download screen followed by the installer
restarting.

![](./images/Pasted%20image%2020230215152342.png)

The default keyboard configuration is almost certainly correct. Press Enter to continue.

![](./images/Pasted%20image%2020230215152418.png)

Select *Ubuntu Server* as the type of install, and press Space to accept
*Search for third-party drivers* then press Enter to continue.

![](./images/Pasted%20image%2020230215160412.png)

Accept the automatically detected network configuration. This is the NAT network we
attached earlier.

![](./images/Pasted%20image%2020230215164628.png)

On the screen to *Configure proxy*, do not enter a proxy address. We will configure
proxy addresses as needed for certain commands later.

![](./images/Pasted%20image%2020230215152558.png)

Accept the default *Ubuntu archive mirror* by pressing Enter.

![](./images/Pasted%20image%2020230215152735.png)

On the next page, *Guided storage configuration*, press Tab until the *Done* option is
highlighted, then press Enter to accept the default configuration.

![](./images/Pasted%20image%2020230215152906.png)

The installer will then present a summary of the disk changes. Press Enter to accept.

![](./images/Pasted%20image%2020230215152936.png)

A confirmation dialog will appear. Press the down arrow key to highlight *Continue*,
then Enter to accept.

![](./images/Pasted%20image%2020230215153013.png)

Next, set a name, hostname, username, and password. These can all be any value you
choose, but make sure to remember them.

![](./images/Pasted%20image%2020230215164803.png)

Do not enable Ubuntu Pro, it is not free for commercial use.

![](./images/Pasted%20image%2020230215164913.png)

Next, on the *SSH setup* page, select *Install OpenSSH server* by pressing the space button
with the menu option selected. You may wish to import your public SSH keys from GitHub
as well by selecting *from Github* under the *Import SSH identity* dropdown by selecting the
dropdown with the space button. Finally, select *Allow password authentication over SSH* if
you did not import your SSH key from GitHub (you may wish to enable this anyway if you
are not on a public network).

![](./images/Pasted%20image%2020230215164935.png)

You should see a confirmation dialog informing you your SSH public keys have been
fetched. Press Enter to confirm.

![](./images/Pasted%20image%2020230215165046.png)

There are most likely no third-party drivers. Press Enter to continue when the installer
informs you of this.

![](./images/Pasted%20image%2020230215165117.png)

No featured snaps are needed. Press Tab, then Enter to proceed.

![](./images/Pasted%20image%2020230215165153.png)

The install process will now proceed until it is complete. When it is, you will be
presented with an option to reboot. Press Enter to begin the reboot process.

![](./images/Pasted%20image%2020230215165711.png)

You will most likely be presented with an error *Failed unmounting /cdrom*. This is OK, we
will run a command below to shut down the VM and remove the drive. Do not press Enter.

![](./images/Pasted%20image%2020230216090235.png)

In your terminal, run the commands below to power down the VM and remove the ISO drive.

```sh
vboxmanage controlvm Kfx-Ubuntu-22.04 poweroff
vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 1 --device 0 \
    --type dvddrive --medium none
```

Ubuntu set up is now complete. We will test the installation by powering up the VM first:

```sh
vboxmanage startvm Kfx-Ubuntu-22.04
```

The VM should boot, and soon after you will see a login prompt like the one below:

![](./images/Pasted%20image%2020230216090630.png)

Log in by typing your username and password, then shut down the machine by running the command below in the VM.

```sh
sudo shutdown now
```

After booting up, logging in, then shutting the VM down again, we will discover the name
of our Host-Only interface to attach it to our machine.

```sh
vboxmanage list hostonlyifs
```

You should see output similar to the output below.

```
Name:            VirtualBox Host-Only Ethernet Adapter
GUID:            6e8f7365-f167-4ba0-8705-c28dec796c5e
DHCP:            Disabled
IPAddress:       192.168.56.1
NetworkMask:     255.255.255.0
IPV6Address:     fe80::8921:e7bb:efa2:72e9
IPV6NetworkMaskPrefixLength: 64
HardwareAddress: 0a:00:27:00:00:3e
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter
```

If there is *no* output (that is, the list is empty), we need to create a Host-Only
network by running the command below. Otherwise, you can move on.

```sh
vboxmanage hostonlyif create
```

Followed by:

```sh
vboxmanage list hostonlyifs
``` 

You will see some output of the form below, where the *Name* field is the important
information.

```
Name:            VirtualBox Host-Only Ethernet Adapter
GUID:            6e8f7365-f167-4ba0-8705-c28dec796c5e
DHCP:            Disabled
IPAddress:       192.168.56.1
NetworkMask:     255.255.255.0
IPV6Address:     fe80::8921:e7bb:efa2:72e9
IPV6NetworkMaskPrefixLength: 64
HardwareAddress: 0a:00:27:00:00:3e
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter

```

We then modify the VM again to attach our Host-Only interface.

```sh
vboxmanage modifyvm Kfx-Ubuntu-22.04 --nic2 hostonly `
    --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter" --nictype2 82540EM 
```

<!--Before booting our machine back up, we'll identify some information about the Host-Only network interface we have created. First, we'll discover its interface index.

```powershell
PS > $index = Get-NetAdapter | Where-Object {$_.InterfaceDescription -eq "VirtualBox Host-Only Ethernet Adapter"} | Select -Property ifIndex
PS > Get-NetIPAddress | Where-Object {$_.AddressFamily -eq "IPv4" -and $_.InterfaceIndex -eq $index}
```

You should see output similar to the output below.

```
IPAddress         : 192.168.56.1
InterfaceIndex    : 62
InterfaceAlias    : Ethernet 2
AddressFamily     : IPv4
Type              : Unicast
PrefixLength      : 24
PrefixOrigin      : Manual
SuffixOrigin      : Manual
AddressState      : Preferred
ValidLifetime     : Infinite ([TimeSpan]::MaxValue)
PreferredLifetime : Infinite ([TimeSpan]::MaxValue)
SkipAsSource      : False
PolicyStore       : ActiveStore
```
-->

After creating the Host-Only interface and attaching the NIC, we will boot our machine
back up.

```sh
vboxmanage startvm Kfx-Ubuntu-22.04
```

To use the Host-Only interface, we need to enable it in our VM. On the command line of
the vm, run:

```sh
sudo ip addr
```

You should see output similar to the below. Note that the interface names (the names
starting with `enp`) may be different, so make a note of them. The first name is the NAT
network interface, and should have an IP address assigned (in this case `10.0.2.15`).
The second is the Host-Only  network interface, and will likely not have an IP address
assigned.

![](./images/Pasted%20image%2020230216100831.png)

We will now use Netplan to configure networking for the VM. If you have not used it
before, feel free to take a look at the [netplan docs](https://netplan.io/reference/),
although for this tutorial you can simply copy the configurations provided. In the VM,
run `vim` to edit the configuration file. If you are not comfortable using `vim`, feel
free to use `nano` instead (`sudo nano /etc/netplan/99_config.yaml`).

```sh
sudo vim /etc/netplan/99_config.yaml
```

This will open the text editor. Type the following configuration. Note that indentation
characters are spaces. If the names of your network interfaces printed above are
different than those in this configuration file, be sure to substitute the values
displayed in your VM.

```yaml
network:
	version: 2
	renderer: networkd
	ethernets:
		enp0s3:
			dhcp4: true
		enp0s8:
			dhcp4: true
```

Save the file (`:x` in `vim` or `Ctrl+X, Y, Enter` in `nano`). Then run:

```sh
sudo netplan generate
sudo netplan apply
```

This will apply the new network configuration. Finally, shut down the machine.

```sh
sudo shutdown now
```

Now that we have our network interfaces configured, we can boot the machine in *headless*
mode to avoid needing GUI windows and connect via SSH instead. Boot up the machine in
headless mode.

```sh
vboxmanage startvm Kfx-Ubuntu-22.04 --type headless
```

**Note:** While running in headless mode, the VM can be shut down at any time by running:

```sh
vboxmanage controlvm Kfx-Ubuntu-22.04 poweroff
```

After booting the machine, we will determine the IP address of its Host-Only network
interface to allow us to connect via SSH.

```sh
MAC = vboxmanage showvminfo Kfx-Ubuntu-22.04 \
    | grep -oE "MAC:\s+([0-9A-F]+).*VirtualBox Host-Only Ethernet Adapter"
vboxmanage dhcpserver findlease \
    --interface "VirtualBox Host-Only Ethernet Adapter" --mac-address "${MAC}"
```

After running these two commands, you should get output similar to the below.

```
IP Address:  192.168.56.105
MAC Address: 08:00:27:03:f9:81
State:       acked
Issued:      2023-02-16T18:24:23Z (1676571863)
Expire:      2023-02-16T18:34:23Z (1676572463)
TTL:         600 sec, currently 372 sec left
```

Now, you can SSH to this IP address:

```sh
$ ssh rhart@192.168.56.105
The authenticity of host '192.168.56.105 (192.168.56.105)' can't be established.
ECDSA key fingerprint is SHA256:x1i0Fp+FHryUZgVKxjMEW45XiWll/gWG1G+HojdYu6k.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.56.105' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-60-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Thu Feb 16 06:28:54 PM UTC 2023

  System load:  0.0                Processes:               170
  Usage of /:   10.6% of 61.71GB   Users logged in:         0
  Memory usage: 5%                 IPv4 address for enp0s3: 10.0.2.15
  Swap usage:   0%                 IPv4 address for enp0s8: 192.168.56.105


62 updates can be applied immediately.
To see these additional updates run: apt list --upgradable


Last login: Thu Feb 16 18:04:36 2023
rhart@kfx-ubuntu-2204:~$
```

We now have a working SSH-able VirtualBox VM! Next, we'll install KF/x Xen on it and
prepare the machine for fuzzing.

### Installing KF/x

To install the Xen Hypervisor, first download the `kfx-bundle` deb package from
[the project releases tab](https://github.com/intel/applications.security.fuzzing.kernel-fuzzer-for-xen-project/releases).
This tutorial uses the `4.16.1-0.0.1-git-184b844` version, but you should download the
latest release. Because you need to be on the Intel VPN and authorized through SSO to
download releases from GitHub, you will need to download this release file from your web
browser to your host machine. After downloading, you can transfer the file to your guest
machine (*note*: this assumes the release was downloaded to the `~/Downloads` directory.
If your downloads are configured to go elsewhere, substitute the command appropriately).

```sh
$ cd Downloads
$ sftp rhart@192.168.56.105
$ put kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
Uploading kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb to /home/rhart/kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb    100%   75MB 113.9MB/s   00:00
```

After transferring the package to your guest machine, return to your SSH window and run
the commands below. **Note**: If your host machine is currently connected to the Intel
VPN, you will need to add the options
`-o Acquire::http::Proxy="http://proxy-us.intel.com:911" -o Acquire::http::Proxy="http://proxy-us.intel.com:912"`
after `apt` in the install command.

```sh
chmod 777 ./kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb   
sudo apt install ./kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
```

You'll see output something like this:

```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Note, selecting 'kfx-bundle' instead of './kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb'
The following additional packages will be installed:
  genisoimage libasyncns0 libfdt1 libflac8 libfuse2 libjpeg-turbo8 libjpeg8 libogg0 libopus0  
  libpixman-1-0 libpulse0 libsndfile1 libvorbis0a libvorbisenc2 libx11-xcb1 libyajl2
Suggested packages:
  wodim cdrkit-doc opus-tools pulseaudio
The following NEW packages will be installed:
=> GRUB_TIMEOUT=30 seconds
=> GRUB_TIMEOUT_STYLE=menu
=> dom0 Memory:    1962 MB
=> dom0 CPU cores: 1 Cores
=> Xen Options: dom0_mem=1962M,max=1962M dom0_max_vcpus=1 hap_1gb=false hap_2mb=false loglvl=all guest_loglvl=all earlyprintk=xen vpmu=bts hpet=legacy-replacement iommu=no-sharept spec-ctrl=0 altp2m=1 xpti=0
=> Linux With Xen Options:  splash
!  If you need to make changes to these options,
!  edit /etc/default/grub.d/xen.cfg then run
!  'sudo update-grub' to update the GRUB configuration.
------------------------------------------
WARNING: GRUB_DEFAULT changed to boot into Xen by default
!         Edit /etc/default/grub.d/xen.cfg to avoid this warning.
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
dpkg: warning: version '/boot/xen.gz' has bad syntax: version number does not start with digit
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Warning: os-prober will not be executed to detect other bootable partitions.
Systems on them will not be added to the GRUB boot configuration.
Check GRUB_DISABLE_OS_PROBER documentation entry.
done
Created symlink /etc/systemd/system/multi-user.target.wants/xen-qemu-dom0-disk-backend.service → /usr/local/lib/systemd/system/xen-qemu-dom0-disk-backend.service.
Created symlink /etc/systemd/system/multi-user.target.wants/xen-init-dom0.service → /usr/local/lib/systemd/system/xen-init-dom0.service.
Created symlink /etc/systemd/system/multi-user.target.wants/xenconsoled.service → /usr/local/lib/systemd/system/xenconsoled.service.add xenfs to /etc/fstab
Detected system is not running on Xen, checking EPT support in /proc/cpuinfo...
Processing triggers for libc-bin (2.35-0ubuntu3.1) ...
Processing triggers for man-db (2.10.2-1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
```

Next, you will need to restart your VM machine to reboot into the Xen hypervisor. Run:

```sh
sudo reboot now
``` 

Ubuntu with Xen Hypervisor will now be the default boot option, and your machine should
boot into Xen after 30 seconds (if you would like, you can view the screen at boot time
by selecting the *Show* option in the *Oracle VM VirtualBox Manager* window to monitor the
progress, or you can simply wait until SSh connects). After approximately 3 minutes
(depending on the speed of your machine), you will be able to reconnect via SSH. 

To ensure you are running in the Xen hypervisor, run:

```sh
xen-detect
```

You should see:

```
Running in PV context on Xen V4.16.
```

This means we have successfully installed the Xen hypervisor!

## MacOS Host

This section walks through installation of Ubuntu in a VM and installation of KF/x on
Ubuntu in that VM for MacOS host machines. These instructions are tested on a Ubuntu
22.04 host machine as well as a Fedora 37 host machine, but should work with few
modifications on other distributions.

### Install VirtualBox (MacOS)

For Intel Macs, you can download VirtualBox from the [Oracle VirtualBox Downloads
Page](https://www.virtualbox.org/wiki/Downloads).  Apple Silicon Mac support is in Beta,
and you can download VirtualBox for Apple Silicon Macs
[here](https://www.virtualbox.org/wiki/Testbuilds). Note that on Apple Silicon Macs, you
may need to download the x86 version of Ubuntu instead of the amd64 version, and other
unknown issues may occur. As of last writing, M2 macbooks will boot Ubuntu 22.04.2, but
will crash before the installation dialogue appears.

### Create a Ubuntu 22.04 Virtual Machine (MacOS)

#### Download Ubuntu 22.04.2 LTS

First, download the [Ubuntu 22.04.2 LTS operating system image](https://releases.ubuntu.com/22.04/ubuntu-22.04.2-live-server-amd64.iso)
from Canonical [here](https://releases.ubuntu.com/22.04/). We highly recommend using the
*Server* image, and the documentation below uses that image. This tutorial will assume
the image has been downloaded to `~/Downloads/ubuntu-22.04.2-live-server-amd64.iso`.

#### Ensure VBoxManage Works

Open a terminal and ensure the output of the command:

```sh
vboxmanage --version
```

matches the version you installed.

#### Create and Configure Ubuntu 22.04.2 LTS Virtual Machine

First, create the Virtual Machine and register it with VirtualBox.

```sh
vboxmanage createvm --name Kfx-Ubuntu-22.04 --register
```

Now, we will set up our VM. There are many settings here, most of which do not need
modification. Some settings may be adjusted depending on your hardware, however:

- `--memory` - `4096` MB is a *minimum* and you should increase this value to `8192` or
  `16384` if you have enough RAM available.
- `--cpus` - `2` CPUs is a *minimum* and you should increase this value as much as
  possible.

To understand the remaining settings, you can consult the
[documentation](https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/vboxmanage-modifyvm.html).

```sh
vboxmanage modifyvm Kfx-Ubuntu-22.04 \
	--ostype Ubuntu_64 \
	--memory 4096 \
	--cpus 2 \
	--vram 33 \
	--cpuexecutioncap 100 \
	--hpet off \
	--cpu-profile host \
	--chipset piix3 \
	--firmware bios \
	--pae off \
	--longmode on \
	--triplefaultreset off \
	--apic on \
	--x2apic on \
	--hwvirtex on \
	--boot1 disk \
	--boot2 dvd \
	--boot3 none \
	--boot4 none \
	--acpi on \
	--ioapic on \
	--biosapic apic \
	--biossystemtimeoffset 0 \
	--rtcuseutc on \
	--nestedpaging on \
	--largepages on \
	--vtxvpid on \
	--paravirtprovider kvm \
	--graphicscontroller vmsvga \
	--teleporter off \
	--tracing-enabled off \
	--autostart-enabled off \
	--nic1 nat \
	--nictype1 82540EM \
	--cableconnected1 on
```

Our machine needs a hard drive. We will create a virtual disk in a location with
sufficient storage, and attach both the virtual disk and our Ubuntu 22.04.2 ISO to the
VM. The created disk will be 128GB in size, enough to store at least one MacOS image.
If size is very constrained, use `98304`, or 96GB instead.

**Note**: Be sure to change:

- The path to your downloaded ISO file, if it is different
- The path to the `.vdi` file you are about to create and use, if you would like to
  place it elsewhere (for example, an alternate drive)

We will first create a directory in the location we wish to create a Virtual Hard Disk.
You may put this location anywhere, even a removable drive, but we default to the
directory VirtualBox uses.

```sh
vboxmanage createhd --filename "~/VirtualBox VMs/Kfx-Ubuntu-22.04.vdi" \
    --size 131072
vboxmanage storagectl Kfx-Ubuntu-22.04 --add sata --controller IntelAHCI \
    --name "SATA"
vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 0 --device 0 \
    --type hdd --medium "~/VirtualBox VMs/Kfx-Ubuntu-22.04.vdi"
vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 1 --device 0 \
    --type dvddrive --medium "~/Downloads/ubuntu-22.04.2-live-server-amd64.iso"
```

You should now have a fully configured VM ready to install Ubuntu 22.04.2.

### Install Ubuntu 22.04.2 (MacOS Host)

With our VM created and configured, we can now set up Ubuntu 22.04.2. Run the command
below to start the VM. A VirtualBox GUI window should appear with the machine video
output soon after running the command.

```sh
vboxmanage startvm Kfx-Ubuntu-22.04
```

After booting, the machine should open to the Ubuntu 22.04.2 installer. At the language
select screen, select English by pressing Enter.

![](./images/Pasted%20image%2020230215151835.png)

On the next screen, press the Up Arrow to select *Update to the new installer*, then press
Enter to confirm. You should see a brief download screen followed by the installer
restarting.

![](./images/Pasted%20image%2020230215152342.png)

The default keyboard configuration is almost certainly correct. Press Enter to continue.

![](./images/Pasted%20image%2020230215152418.png)

Select *Ubuntu Server* as the type of install, and press Space to accept
*Search for third-party drivers* then press Enter to continue.

![](./images/Pasted%20image%2020230215160412.png)

Accept the automatically detected network configuration. This is the NAT network we
attached earlier.

![](./images/Pasted%20image%2020230215164628.png)

On the screen to *Configure proxy*, do not enter a proxy address. We will configure
proxy addresses as needed for certain commands later.

![](./images/Pasted%20image%2020230215152558.png)

Accept the default *Ubuntu archive mirror* by pressing Enter.

![](./images/Pasted%20image%2020230215152735.png)

On the next page, *Guided storage configuration*, press Tab until the *Done* option is
highlighted, then press Enter to accept the default configuration.

![](./images/Pasted%20image%2020230215152906.png)

The installer will then present a summary of the disk changes. Press Enter to accept.

![](./images/Pasted%20image%2020230215152936.png)

A confirmation dialog will appear. Press the down arrow key to highlight *Continue*,
then Enter to accept.

![](./images/Pasted%20image%2020230215153013.png)

Next, set a name, hostname, username, and password. These can all be any value you
choose, but make sure to remember them.

![](./images/Pasted%20image%2020230215164803.png)

Do not enable Ubuntu Pro, it is not free for commercial use.

![](./images/Pasted%20image%2020230215164913.png)

Next, on the *SSH setup* page, select *Install OpenSSH server* by pressing the space button
with the menu option selected. You may wish to import your public SSH keys from GitHub
as well by selecting *from Github* under the *Import SSH identity* dropdown by selecting the
dropdown with the space button. Finally, select *Allow password authentication over SSH* if
you did not import your SSH key from GitHub (you may wish to enable this anyway if you
are not on a public network).

![](./images/Pasted%20image%2020230215164935.png)

You should see a confirmation dialog informing you your SSH public keys have been
fetched. Press Enter to confirm.

![](./images/Pasted%20image%2020230215165046.png)

There are most likely no third-party drivers. Press Enter to continue when the installer
informs you of this.

![](./images/Pasted%20image%2020230215165117.png)

No featured snaps are needed. Press Tab, then Enter to proceed.

![](./images/Pasted%20image%2020230215165153.png)

The install process will now proceed until it is complete. When it is, you will be
presented with an option to reboot. Press Enter to begin the reboot process.

![](./images/Pasted%20image%2020230215165711.png)

You will most likely be presented with an error *Failed unmounting /cdrom*. This is OK, we
will run a command below to shut down the VM and remove the drive. Do not press Enter.

![](./images/Pasted%20image%2020230216090235.png)

In your terminal, run the commands below to power down the VM and remove the ISO drive.

```sh
vboxmanage controlvm Kfx-Ubuntu-22.04 poweroff
vboxmanage storageattach Kfx-Ubuntu-22.04 --storagectl "SATA" --port 1 --device 0 \
    --type dvddrive --medium none
```

Ubuntu set up is now complete. We will test the installation by powering up the VM first:

```sh
vboxmanage startvm Kfx-Ubuntu-22.04
```

The VM should boot, and soon after you will see a login prompt like the one below:

![](./images/Pasted%20image%2020230216090630.png)

Log in by typing your username and password, then shut down the machine by running the command below in the VM.

```sh
sudo shutdown now
```

After booting up, logging in, then shutting the VM down again, we will discover the name
of our Host-Only interface to attach it to our machine.

```sh
vboxmanage list hostonlyifs
```

You should see output similar to the output below.

```
Name:            VirtualBox Host-Only Ethernet Adapter
GUID:            6e8f7365-f167-4ba0-8705-c28dec796c5e
DHCP:            Disabled
IPAddress:       192.168.56.1
NetworkMask:     255.255.255.0
IPV6Address:     fe80::8921:e7bb:efa2:72e9
IPV6NetworkMaskPrefixLength: 64
HardwareAddress: 0a:00:27:00:00:3e
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter
```

If there is *no* output (that is, the list is empty), we need to create a Host-Only
network by running the command below. Otherwise, you can move on.

```sh
vboxmanage hostonlyif create
```

Followed by:

```sh
vboxmanage list hostonlyifs
``` 

You will see some output of the form below, where the *Name* field is the important
information.

```
Name:            VirtualBox Host-Only Ethernet Adapter
GUID:            6e8f7365-f167-4ba0-8705-c28dec796c5e
DHCP:            Disabled
IPAddress:       192.168.56.1
NetworkMask:     255.255.255.0
IPV6Address:     fe80::8921:e7bb:efa2:72e9
IPV6NetworkMaskPrefixLength: 64
HardwareAddress: 0a:00:27:00:00:3e
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter

```

We then modify the VM again to attach our Host-Only interface.

```sh
vboxmanage modifyvm Kfx-Ubuntu-22.04 --nic2 hostonly `
    --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter" --nictype2 82540EM 
```

<!--Before booting our machine back up, we'll identify some information about the Host-Only network interface we have created. First, we'll discover its interface index.

```powershell
PS > $index = Get-NetAdapter | Where-Object {$_.InterfaceDescription -eq "VirtualBox Host-Only Ethernet Adapter"} | Select -Property ifIndex
PS > Get-NetIPAddress | Where-Object {$_.AddressFamily -eq "IPv4" -and $_.InterfaceIndex -eq $index}
```

You should see output similar to the output below.

```
IPAddress         : 192.168.56.1
InterfaceIndex    : 62
InterfaceAlias    : Ethernet 2
AddressFamily     : IPv4
Type              : Unicast
PrefixLength      : 24
PrefixOrigin      : Manual
SuffixOrigin      : Manual
AddressState      : Preferred
ValidLifetime     : Infinite ([TimeSpan]::MaxValue)
PreferredLifetime : Infinite ([TimeSpan]::MaxValue)
SkipAsSource      : False
PolicyStore       : ActiveStore
```
-->

After creating the Host-Only interface and attaching the NIC, we will boot our machine
back up.

```sh
vboxmanage startvm Kfx-Ubuntu-22.04
```

To use the Host-Only interface, we need to enable it in our VM. On the command line of
the vm, run:

```sh
sudo ip addr
```

You should see output similar to the below. Note that the interface names (the names
starting with `enp`) may be different, so make a note of them. The first name is the NAT
network interface, and should have an IP address assigned (in this case `10.0.2.15`).
The second is the Host-Only  network interface, and will likely not have an IP address
assigned.

![](./images/Pasted%20image%2020230216100831.png)

We will now use Netplan to configure networking for the VM. If you have not used it
before, feel free to take a look at the [netplan docs](https://netplan.io/reference/),
although for this tutorial you can simply copy the configurations provided. In the VM,
run `vim` to edit the configuration file. If you are not comfortable using `vim`, feel
free to use `nano` instead (`sudo nano /etc/netplan/99_config.yaml`).

```sh
sudo vim /etc/netplan/99_config.yaml
```

This will open the text editor. Type the following configuration. Note that indentation
characters are spaces. If the names of your network interfaces printed above are
different than those in this configuration file, be sure to substitute the values
displayed in your VM.

```yaml
network:
	version: 2
	renderer: networkd
	ethernets:
		enp0s3:
			dhcp4: true
		enp0s8:
			dhcp4: true
```

Save the file (`:x` in `vim` or `Ctrl+X, Y, Enter` in `nano`). Then run:

```sh
sudo netplan generate
sudo netplan apply
```

This will apply the new network configuration. Finally, shut down the machine.

```sh
sudo shutdown now
```

Now that we have our network interfaces configured, we can boot the machine in *headless*
mode to avoid needing GUI windows and connect via SSH instead. Boot up the machine in
headless mode.

```sh
vboxmanage startvm Kfx-Ubuntu-22.04 --type headless
```

**Note:** While running in headless mode, the VM can be shut down at any time by running:

```sh
vboxmanage controlvm Kfx-Ubuntu-22.04 poweroff
```

After booting the machine, we will determine the IP address of its Host-Only network
interface to allow us to connect via SSH.

```sh
MAC = vboxmanage showvminfo Kfx-Ubuntu-22.04 \
    | grep -oE "MAC:\s+([0-9A-F]+).*VirtualBox Host-Only Ethernet Adapter"
vboxmanage dhcpserver findlease \
    --interface "VirtualBox Host-Only Ethernet Adapter" --mac-address "${MAC}"
```

After running these two commands, you should get output similar to the below.

```
IP Address:  192.168.56.105
MAC Address: 08:00:27:03:f9:81
State:       acked
Issued:      2023-02-16T18:24:23Z (1676571863)
Expire:      2023-02-16T18:34:23Z (1676572463)
TTL:         600 sec, currently 372 sec left
```

Now, you can SSH to this IP address:

```sh
$ ssh rhart@192.168.56.105
The authenticity of host '192.168.56.105 (192.168.56.105)' can't be established.
ECDSA key fingerprint is SHA256:x1i0Fp+FHryUZgVKxjMEW45XiWll/gWG1G+HojdYu6k.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.56.105' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 22.04.2 LTS (GNU/MacOS 5.15.0-60-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Thu Feb 16 06:28:54 PM UTC 2023

  System load:  0.0                Processes:               170
  Usage of /:   10.6% of 61.71GB   Users logged in:         0
  Memory usage: 5%                 IPv4 address for enp0s3: 10.0.2.15
  Swap usage:   0%                 IPv4 address for enp0s8: 192.168.56.105


62 updates can be applied immediately.
To see these additional updates run: apt list --upgradable


Last login: Thu Feb 16 18:04:36 2023
rhart@kfx-ubuntu-2204:~$
```

We now have a working SSH-able VirtualBox VM! Next, we'll install KF/x Xen on it and
prepare the machine for fuzzing.

### Installing KF/x

To install the Xen Hypervisor, first download the `kfx-bundle` deb package from
[the project releases tab](https://github.com/intel-sandbox/applications.security.fuzzing.windows-kernel-fuzzer-for-xen-project/releases).
This tutorial uses the `4.16.1-0.0.1-git-184b844` version, but you should download the
latest release. Because you need to be on the Intel VPN and authorized through SSO to
download releases from GitHub, you will need to download this release file from your web
browser to your host machine. After downloading, you can transfer the file to your guest
machine (*note*: this assumes the release was downloaded to the `~Downloads` directory.
If your downloads are configured to go elsewhere, substitute the command appropriately).

```sh
$ cd Downloads
$ sftp rhart@192.168.56.105
sftp> put kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
Uploading kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb to /home/rhart/kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb    100%   75MB 113.9MB/s   00:00
```

After transferring the package to your guest machine, return to your SSH window and run
the commands below. **Note**: If your host machine is currently connected to the Intel
VPN, you will need to add the options
`-o Acquire::http::Proxy="http://proxy-us.intel.com:911" -o Acquire::http::Proxy="http://proxy-us.intel.com:912"`
after `apt` in the install command.

```sh
chmod 777 ./kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb   
sudo apt install ./kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb
```

You'll see output something like this:

```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Note, selecting 'kfx-bundle' instead of './kfx-bundle_4.16.1-0.0.1-git-184b844-jammy_amd64.deb'
The following additional packages will be installed:
  genisoimage libasyncns0 libfdt1 libflac8 libfuse2 libjpeg-turbo8 libjpeg8 libogg0 libopus0  
  libpixman-1-0 libpulse0 libsndfile1 libvorbis0a libvorbisenc2 libx11-xcb1 libyajl2
Suggested packages:
  wodim cdrkit-doc opus-tools pulseaudio
The following NEW packages will be installed:
=> GRUB_TIMEOUT=30 seconds
=> GRUB_TIMEOUT_STYLE=menu
=> dom0 Memory:    1962 MB
=> dom0 CPU cores: 1 Cores
=> Xen Options: dom0_mem=1962M,max=1962M dom0_max_vcpus=1 hap_1gb=false hap_2mb=false loglvl=all guest_loglvl=all earlyprintk=xen vpmu=bts hpet=legacy-replacement iommu=no-sharept spec-ctrl=0 altp2m=1 xpti=0
=> MacOS With Xen Options:  splash
!  If you need to make changes to these options,
!  edit /etc/default/grub.d/xen.cfg then run
!  'sudo update-grub' to update the GRUB configuration.
------------------------------------------
WARNING: GRUB_DEFAULT changed to boot into Xen by default
!         Edit /etc/default/grub.d/xen.cfg to avoid this warning.
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
dpkg: warning: version '/boot/xen.gz' has bad syntax: version number does not start with digit
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Found linux image: /boot/vmlinuz-5.15.0-43-generic
Found initrd image: /boot/initrd.img-5.15.0-43-generic
Warning: os-prober will not be executed to detect other bootable partitions.
Systems on them will not be added to the GRUB boot configuration.
Check GRUB_DISABLE_OS_PROBER documentation entry.
done
Created symlink /etc/systemd/system/multi-user.target.wants/xen-qemu-dom0-disk-backend.service → /usr/local/lib/systemd/system/xen-qemu-dom0-disk-backend.service.
Created symlink /etc/systemd/system/multi-user.target.wants/xen-init-dom0.service → /usr/local/lib/systemd/system/xen-init-dom0.service.
Created symlink /etc/systemd/system/multi-user.target.wants/xenconsoled.service → /usr/local/lib/systemd/system/xenconsoled.service.add xenfs to /etc/fstab
Detected system is not running on Xen, checking EPT support in /proc/cpuinfo...
Processing triggers for libc-bin (2.35-0ubuntu3.1) ...
Processing triggers for man-db (2.10.2-1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
```

Next, you will need to restart your machine to reboot into the Xen hypervisor. Run:

```sh
sudo reboot now
``` 

Ubuntu with Xen Hypervisor will now be the default boot option, and your machine should
boot into Xen after 30 seconds (if you would like, you can view the screen at boot time
by selecting the *Show* option in the *Oracle VM VirtualBox Manager* window to monitor the
progress, or you can simply wait until SSh connects). After approximately 3 minutes
(depending on the speed of your machine), you will be able to reconnect via SSH. 

To ensure you are running in the Xen hypervisor, run:

```sh
xen-detect
```

You should see:

```
Running in PV context on Xen V4.16.
```

This means we have successfully installed the Xen hypervisor!
