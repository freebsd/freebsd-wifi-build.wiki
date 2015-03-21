# Bringing FreeBSD up on the Carambola 2

# Introduction

FreeBSD-HEAD now has sufficient support to bring up the wireless support on the Carambola 2.

# Hardware

The Carambola 2 (http://8devices.com/carambola-2) is an AR9330 based board with:

- AR9330 SoC
- 1x1 2GHz 802.11n support
- 16MiB NOR flash
- 64MiB RAM
- Five 10/100 ethernet ports via an on-chip ethernet switch
- USB host port
- RS232 console port
- Lots of GPIO pins

The development board breaks these out:

- 2 x 10/100 ports
- Reset and GPIO button
- USB Host port
- Power and RS232 console via mini-USB

# Bringing up FreeBSD

- Install the build scripts
- Create /tftpboot/
- Install the lzma port - the default lzma compressor doesn't generate compatible images for uboot!
- (TODO) build an updated uboot port with the lzma kernel support
- Build FreeBSD:

```
# cd /path/to/head/checkout/src
# /path/to/buildscripts/build carambola2 buildworld buildkernel installworld installkernel distribution mfsroot fsimage uboot
```

- Power up the board via mini-USB and connect via console
- Press the escape key to interrupt the boot process (Any other key will expedite the timeout):

```
    U-Boot 1.1.4 (Feb  8 2013 - 11:41:32)
    
    AP121-2MB (ar9330) U-boot
    DRAM:  
    sri
    ar7240_ddr_initial_config(145): python ddr init
    #### TAP VALUE 1 = f, 2 = 10
    64 MB
    Top of RAM usable for U-Boot at: 84000000
    Reserving 212k for U-Boot at: 83fc8000
    Reserving 192k for malloc() at: 83f98000
    Reserving 44 Bytes for Board Info at: 83f97fd4
    Reserving 36 Bytes for Global Data at: 83f97fb0
    Reserving 128k for boot params() at: 83f77fb0
    Stack Pointer at: 83f77f98
    Now running in RAM - U-Boot at: 83fc8000
    Flash Manuf Id 0xef, DeviceId0 0x40, DeviceId1 0x18
    flash size 16777216, sector count = 256
    Flash: 16 MB
    In:    serial
    Out:   serial
    Err:   serial
    Net:   ag7240_enet_initialize...
    No valid address in Flash. Using fixed address
    No valid address in Flash. Using fixed address
    : cfg1 0x5 cfg2 0x7114
    eth0: 00:03:7f:09:0b:ad
    eth0 up
    : cfg1 0xf cfg2 0x7214
    eth1: 00:03:7f:09:0b:ad
    athrs26_reg_init_lan
    ATHRS26: resetting s26
    ATHRS26: s26 reset done
    eth1 up
    eth0, eth1
    Hit any key to stop autoboot:  0 
```

- Erase the existing openwrt image:

```
    ar7240> erase 0x9f050000 +0xd90000
    Erase Flash from 0x9f050000 to 0x9fddffff in Bank # 1 
    First 0x5 last 0xdd sector size 0x10000
     221
    Erased 217 sectors
```

- Setup the default IP address for local and tftp server:

```
    ar7240> setenv ipaddr 192.168.169.3
    ar7240> setenv serverip 192.168.169.2
```

- TFTP and flash the combined userland/kernel. Ensure that the resulting image is no bigger than 0xfbb000 bytes else you will overwrite the calibration data!

```
ar7240> tftpboot 0x80050000 carambola2.flashinst.img
Using eth1 device
TFTP from server 192.168.13.11; our IP address is 192.168.13.10
Filename 'carambola2.flashinst.img'.
Load address: 0x80050000
Loading: #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 #################################################################
	 ##########################################################
done
Bytes transferred = 5621248 (55c600 hex)
ar7240> cp.b 0x80050000 0x9f050000 $filesize
Copy to Flash... .....................................................................................done
ar7240> 

```

- Reboot by typing "reset" and ensure it boots FreeBSD.

```
