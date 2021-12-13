# WSL Setup
The following has been tested on Windows 10 Version 21H1, WSl 2 Ubuntu 20.04 LTS, usbipd-win 1.3.0.

Following instructions copied and modified from:
1. [usbipd-win](https://github.com/dorssel/usbipd-win) to install usbipd on windows.
2. [usbipd-win WSL wiki](https://github.com/dorssel/usbipd-win/wiki/WSL-support) to install in WSL under WSL setup. Building kernel is not required, and we will deal with udev rules in next section, skip over.


## How to install usbipd on Windows

This software requires Microsoft Windows 8 / Microsoft Windows Server 2012 or newer;
it does not depend on any other software.

Run the installer (.msi) from the [latest release](https://github.com/dorssel/usbipd-win/releases/latest)
on the Windows machine where your USB device is connected.

Alternatively, use the Windows Package Manager:

```powershell
winget install --interactive --exact dorssel.usbipd-win
```

If you leave out `--interactive`, winget may immediately restart your computer if that is required to install the drivers.

This will install:

- A service called `usbipd` (display name: USBIP Device Host).\
  You can check the status of this service using the Services app from Windows.
- A command line tool `usbipd`.\
  The location of this tool will be added to the `PATH` environment variable.
- A firewall rule called `usbipd` to allow all local subnets to connect to the service.\
  You can modify this firewall rule to fine tune access control.\
  :information_source:\
  If you are using a third-party firewall, you may have to reconfigure it to allow
  incoming connections on TCP port 3240.

## How to install usbipd on Linux

Running uname -a from within WSL should report a kernel version of 5.10.60.1 or later. You’ll need to be running a WSL 2 distro.

From within WSL, install the user space tools for USB/IP and a database of USB hardware identifiers. On Ubuntu, run this command.

```bash
sudo apt install linux-tools-5.4.0-77-generic hwdata
```

Edit /etc/sudoers so that root can find the usbip command. On Ubuntu, run this command.
```bash
sudo visudo
```
Add /usr/lib/linux-tools/5.4.0-77-generic to the beginning of secure_path. After editing, the line should look similar to this.
```bash
Defaults secure_path="/usr/lib/linux-tools/5.4.0-77-generic:/usr/local/sbin:..."
```


At this point the `usbip` command should be available to root, and running `sudo usbip` in WSL should successfully find the command. For non-root access, edit your `.bashrc` to add an alias.

```bash
alias usbip=/usr/lib/linux-tools/5.4.0-77-generic/usbip
```

Note that depending on your application, you may need to configure udev rules to allow non-root users to access the device. Rules to enable a device must be in place before connecting the device. As a common example for using embedded devices with openocd copy share/openocd/contrib60-openocd.rules to the `/etc/udev/rules.d` folder. 

### *Important Note*
WSL 2 does not include systemd, hence it is unable to execute udev rules on startup and provide permissions that persist across sessions. Read next section for workaround.

## Udev rules
Depending on the packages installed, it might already include udev rules within the `/etc/udev/rules.d` folder. 

```bash
/etc/udev/rules.d                                                                                       01:34:58 PM❯ ls
10-usrp.rules     52-airspy.rules  64-limesuite.rules   88-nuand-bladerf1.rules  88-nuand-bootloader.rules
15-rtl-sdr.rules  53-hackrf.rules  70-snap.snapd.rules  88-nuand-bladerf2.rules  rtl-sdr.rules
```

LimeSDR is used in our project, hence we can look at 64-limesuit.rules
```bash
❯ cat 64-limesuite.rules
SUBSYSTEM=="usb", ATTR{idVendor}=="04b4", ATTR{idProduct}=="8613", SYMLINK+="stream-%k", MODE="666"
SUBSYSTEM=="usb", ATTR{idVendor}=="04b4", ATTR{idProduct}=="00f1", SYMLINK+="stream-%k", MODE="666"
SUBSYSTEM=="usb", ATTR{idVendor}=="0403", ATTR{idProduct}=="601f", SYMLINK+="stream-%k", MODE="666"
SUBSYSTEM=="usb", ATTR{idVendor}=="1d50", ATTR{idProduct}=="6108", SYMLINK+="stream-%k", MODE="666"
SUBSYSTEM=="xillybus", MODE="666", OPTIONS="last_rule"

SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", MODE="0666", SYMLINK+="serial"
```
From the above, LimeSDR is identified by its Vendor and Product id of 1d50:6108, where we are granting read and write access "666".

You can create your own Udev rule file with reference to the above for your own device.


## Launching on every startup
Add the following instructions to `~/.bashrc` or relevant shell equivalent like `~/.zshrc`. This will cause the Udev rules to be reloaded every time the WSL terminal is started.

```bash
# Auto reload udev for USB passthrough to work
wsl.exe -u root service udev restart || wsl.exe -u root udevadm control --reload
```
Reload .bashrc
```bash
source ~/.bashrc
```

The above replaces the need to type the following every time you login to WSL:
```bash
sudo service udev restart
sudo udevadm control --reload
```

## Checking connection in Linux
You can check if the device successfully pass through with `lsusb`
```bash
~$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 002: ID 1d50:6108 OpenMoko, Inc. Myriad-RF LimeSDR
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

If udev rules were not correctly applied, the permissions would show up as non read and writable, replace 001/002 with the respective bus and device id from `lsusb`:
```bash
~$ ls -l /dev/bus/usb/001/002
crw------- 1 root root 189, 1 Dec 13 14:21 /dev/bus/usb/001/002
```

Correctly applied according to the udev rules of mode 666:
```bash
~$ ls -l /dev/bus/usb/001/002
crw-rw-rw- 1 root root 189, 1 Dec 13 14:14 /dev/bus/usb/001/002
```

### Checking UHD
Incorrectly applied udev:
```bash
~$ uhd_find_devices
[INFO] [UHD] linux; GNU C++ version 9.3.0; Boost_107100; UHD_3.15.0.0-74-ge35f66e8
libusb: error [_get_usbfs_fd] libusb couldn't open USB device /dev/bus/usb/001/002: Permission denied
libusb: error [_get_usbfs_fd] libusb requires write access to USB device nodes.
No UHD Devices Found
```

Correctly applied udev:
```bash
~$ uhd_find_devices
[INFO] [UHD] linux; GNU C++ version 9.3.0; Boost_107100; UHD_3.15.0.0-74-ge35f66e8
--------------------------------------------------
-- UHD Device 0
--------------------------------------------------
Device Address:
    serial: 0009072Cxxxxxxxx
    addr: 1d50:6108
    driver: lime
    label: LimeSDR-USB [USB 2.0] 9072Cxxxxxxxx
    media: USB 2.0
    module: FX3
    name: LimeSDR-USB
    type: soapy
```

### Checking SoapySDRUtil
Incorrectly applied udev:
```bash
~$ SoapySDRUtil --probe
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################

Probe device
[INFO] [UHD] linux; GNU C++ version 9.3.0; Boost_107100; UHD_3.15.0.0-74-ge35f66e8
libusb: error [_get_usbfs_fd] libusb couldn't open USB device /dev/bus/usb/001/002: Permission denied
libusb: error [_get_usbfs_fd] libusb requires write access to USB device nodes.
Error probing device: SoapySDR::Device::make() no driver specified and no enumeration results
```

Correctly applied udev:
```bash
~$ SoapySDRUtil --probe
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################

Probe device
[INFO] Make connection: 'LimeSDR-USB [USB3.0] 9072Cxxxxxxxx'
[INFO] Reference clock 30.72 MHz
[INFO] Device name: LimeSDR-USB
[INFO] Reference: 30.72 MHz
[INFO] LMS70002M register cache: Disabled

---------------------------------------------------
-- Device identification
---------------------------------------------------
  driver=FX3
  hardware=LimeSDR-USB
  boardSerialNumber=0x9072Cxxxxxxxx
  firmwareVersion=4
  gatewareVersion=2.23
  hardwareVersion=4
  protocolVersion=1
```