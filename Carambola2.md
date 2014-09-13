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

- TFTP and flash the userland. Ensure that the resulting image is no bigger than 0xfbb000 bytes else you will overwrite the calibration data!

```
    ar7240> tftpboot 0x80050000 mfsroot-carambola2.img.ulzma
    eth0 link down
    FAIL
    Using eth1 device
    TFTP from server 192.168.169.2; our IP address is 192.168.169.3
    Filename 'mfsroot-carambola2.img.ulzma'.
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
             ##############
    done
    Bytes transferred = 4064768 (3e0600 hex)
    ar7240> cp.b 0x80050000 0x9f250000 $filesize
    Copy to Flash... write addr: 9f250000
    done
```

- TFTP and flash the kernel. Ensure that the resulting image is no bigger than 0x200000 bytes (2 megabytes) or it will overwrite the userland!

```
    ar7240> tftpboot 0x80050000 kernel.CARAMBOLA2.lzma.uImage
    eth0 link down
    FAIL
    Using eth1 device
    TFTP from server 192.168.169.2; our IP address is 192.168.169.3
    Filename 'kernel.CARAMBOLA2.lzma.uImage'.
    Load address: 0x80050000
    Loading: #################################################################
             #################################################################
             #################################################################
             #######################################################
    done
    Bytes transferred = 1277709 (137f0d hex)
    ar7240> cp.b 0x80050000 0x9f050000 $filesize
    Copy to Flash... write addr: 9f050000
    done
```

- Reboot by typing "reboot" and ensure it boots FreeBSD.

```
# Log

    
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
    ar7240> printenv
    bootdelay=4
    baudrate=115200
    ethaddr=0x00:0xaa:0xbb:0xcc:0xdd:0xee
    eth1addr=0x00:0xaa:0xbb:0xcc:0xdd:0xee
    filesize=430004
    fileaddr=80060000
    bootargs=console=ttyS0,115200
    bootcmd=bootm 9f050000
    serverip=192.168.13.11
    ipaddr=192.168.13.10
    stdin=serial
    stdout=serial
    stderr=serial
    ethact=eth0
    
    Environment size: 289/65532 bytes
    ar7240> setenv ipaddr 192.168.169.3
    ar7240> setenv serverip 192.168.169.2
    ar7240> erase 0x9f050000 +0xd90000
    Erase Flash from 0x9f050000 to 0x9fddffff in Bank # 1 
    First 0x5 last 0xdd sector size 0x10000
     221
    Erased 217 sectors
    ar7240> tftpboot 0x80050000 kernel.CARAMBOLA2
    eth0 link down
    FAIL
    dup 1 speed 1000
    Using eth1 device
    TFTP from server 192.168.169.2; our IP address is 192.168.169.3
    Filename 'kernel.CARAMBOLA2'.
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
             #################################################################
             ###################################
    done
    Bytes transferred = 5835615 (590b5f hex)
    ar7240> tftpboot 0x800050000 kernel.CARAMBOLA2.lzma.uImage
    eth0 link down
    FAIL
    Using eth1 device
    TFTP from server 192.168.169.2; our IP address is 192.168.169.3
    Filename 'kernel.CARAMBOLA2.lzma.uImage'.
    Load address: 0x50000
    Loading: #################################################################
             #################################################################
             #################################################################
             #######################################################
    done
    Bytes transferred = 1277709 (137f0d hex)
    ar7240> cp.b 0x80050000 0x9f250000 $filesize
    Copy to Flash... write addr: 9f250000
    done
    ar7240> printenv
    bootdelay=4
    baudrate=115200
    ethaddr=0x00:0xaa:0xbb:0xcc:0xdd:0xee
    eth1addr=0x00:0xaa:0xbb:0xcc:0xdd:0xee
    bootargs=console=ttyS0,115200
    bootcmd=bootm 9f050000
    stdin=serial
    stdout=serial
    stderr=serial
    ethact=eth1
    filesize=137f0d
    fileaddr=50000
    ipaddr=192.168.169.3
    serverip=192.168.169.2
    
    Environment size: 286/65532 bytes
    ar7240> erase 0x9f050000 +0xd90000
    Erase Flash from 0x9f050000 to 0x9fddffff in Bank # 1 
    First 0x5 last 0xdd sector size 0x10000
     221
    Erased 217 sectors
    ar7240> tftpboot 0x80050000 mfsroot-carambola2.img.ulzma
    eth0 link down
    FAIL
    Using eth1 device
    TFTP from server 192.168.169.2; our IP address is 192.168.169.3
    Filename 'mfsroot-carambola2.img.ulzma'.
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
             ##############
    done
    Bytes transferred = 4064768 (3e0600 hex)
    ar7240> cp.b cp.b 0x80050000 0x9f250000 $filesize
    Usage:
    cp      - memory copy
    
    ar7240> cp.b 0x80050000 0x9f250000 $filesize
    Copy to Flash... write addr: 9f250000
    done
    ar7240> tftpboot 0x80050000 kernel.CARAMBOLA2.lzma.uImage
    eth0 link down
    FAIL
    Using eth1 device
    TFTP from server 192.168.169.2; our IP address is 192.168.169.3
    Filename 'kernel.CARAMBOLA2.lzma.uImage'.
    Load address: 0x80050000
    Loading: #################################################################
             #################################################################
             #################################################################
             #######################################################
    done
    Bytes transferred = 1277709 (137f0d hex)
    ar7240> printenv
    bootdelay=4
    baudrate=115200
    ethaddr=0x00:0xaa:0xbb:0xcc:0xdd:0xee
    eth1addr=0x00:0xaa:0xbb:0xcc:0xdd:0xee
    bootargs=console=ttyS0,115200
    bootcmd=bootm 9f050000
    stdin=serial
    stdout=serial
    stderr=serial
    ethact=eth1
    filesize=137f0d
    fileaddr=80050000
    ipaddr=192.168.169.3
    serverip=192.168.169.2
    
    Environment size: 289/65532 bytes
    ar7240> cp.b 0x80050000 0x9f050000 $filesize
    Copy to Flash... write addr: 9f050000
    done
    ür7240> reset
    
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
    ## Booting image at 9f050000 ...
       Image Name:   FreeBSD
       Created:      2013-06-26   4:47:37 UTC
       Image Type:   MIPS Linux Kernel Image (lzma compressed)
       Data Size:    1277645 Bytes =  1.2 MB
       Load Address: 80050000
       Entry Point:  80050100
       Verifying Checksum at 0x9f050040 ...OK
       Uncompressing Kernel Image ... OK
    No initrd
    ## Transferring control to Linux (at address 80050100) ...
    ## Giving linux memsize in bytes, 67108864
    
    Starting kernel ...
    
    CPU platform: Atheros AR9330 rev 1
    CPU Frequency=400 MHz
    CPU DDR Frequency=400 MHz
    CPU AHB Frequency=200 MHz
    platform frequency: 400000000
    CPU reference clock: 40 MHz
    arguments: 
      a0 = 00000003
      a1 = a3f77fb0
      a2 = a3f783d0
      a3 = 00000010
    Cmd line:argv is invalid
    Environment:
    envp is invalid
    Cache info:
      picache_stride    = 4096
      picache_loopcount = 16
      pdcache_stride    = 4096
      pdcache_loopcount = 8
    cpu0: MIPS Technologies processor v116.147
      MMU: Standard TLB, 16 entries
      L1 i-cache: 4 ways of 512 sets, 32 bytes per line
      L1 d-cache: 4 ways of 256 sets, 32 bytes per line
      Config1=0x9ee3519e<PerfCount,WatchRegs,MIPS16,EJTAG>
      Config3=0x20
    KDB: debugger backends: ddb
    KDB: current backend: ddb
    Copyright (c) 1992-2013 The FreeBSD Project.
    Copyright (c) 1979, 1980, 1983, 1986, 1988, 1989, 1991, 1992, 1993, 1994
            The Regents of the University of California. All rights reserved.
    FreeBSD is a registered trademark of The FreeBSD Foundation.
    FreeBSD 10.0-CURRENT #15 r252181:252237M: Wed Dec 31 16:00:00 PST 1969
        adrian@dummy:/usr/home/adrian/work/freebsd/svn/obj/mipseb/mips.mips/usr/home/adrian/work/freebsd/svn/src/sys/CARAMBOLA2 mips
    gcc version 4.2.1 20070831 patched [FreeBSD]
    real memory  = 67108864 (65536K bytes)
    avail memory = 59002880 (56MB)
    random device not loaded; using insecure entropy
    nexus0: <MIPS32 root nexus>
    clock0: <Generic MIPS32 ticker> on nexus0
    Timecounter "MIPS32" frequency 200000000 Hz quality 800
    Event timer "MIPS32" frequency 200000000 Hz quality 800
    argemdio0: <Atheros AR71xx built-in ethernet interface, MDIO controller> at mem 0x1a000000-0x1a000fff on nexus0
    mdio0: <MDIO> on argemdio0
    mdioproxy0: <MII/MDIO proxy, MDIO side> on mdio0
    arswitch0: <Atheros AR7240 Ethernet Switch> on mdio0
    miibus0: <MII bus> on arswitch0
    ukphy0: <Generic IEEE 802.3u media interface> PHY 0 on miibus0
    ukphy0:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    miibus1: <MII bus> on arswitch0
    ukphy1: <Generic IEEE 802.3u media interface> PHY 1 on miibus1
    ukphy1:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    miibus2: <MII bus> on arswitch0
    ukphy2: <Generic IEEE 802.3u media interface> PHY 2 on miibus2
    ukphy2:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    miibus3: <MII bus> on arswitch0
    ukphy3: <Generic IEEE 802.3u media interface> PHY 3 on miibus3
    ukphy3:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    etherswitch0: <Switch controller> on arswitch0
    mdio1: <MDIO> on arswitch0
    mdioproxy1: <MII/MDIO proxy, MDIO side> on mdio1
    apb0 at irq 4 on nexus0
    uart0: <ar933x> on apb0
    uart0: console (115200,n,8,1)
    gpio0: <Atheros AR71XX GPIO driver> on apb0
    gpio0: [GIANT-LOCKED]
    gpio0: function_set: 0x0
    gpio0: function_clear: 0x0
    gpio0: gpio pinmask=0x1803
    gpioc0: <GPIO controller> on gpio0
    gpiobus0: <GPIO bus> on gpio0
    gpioled0: <GPIO led> at pin(s) 0 on gpiobus0
    gpioled1: <GPIO led> at pin(s) 1 on gpiobus0
    ehci0: <AR71XX Integrated USB 2.0 controller> at mem 0x1b000100-0x1bffffff irq 1 on nexus0
    usbus0: set host controller mode
    usbus0: EHCI version 1.0
    usbus0: set host controller mode
    usbus0 on ehci0
    arge0: <Atheros AR71xx built-in ethernet interface> at mem 0x19000000-0x19000fff irq 2 on nexus0
    miiproxy0: <MII/MDIO proxy, MII side> on arge0
    miiproxy0: attached to target mdio1
    arge0: finishing attachment, phymask 0010, proxy set 
    miibus4: <MII bus> on miiproxy0
    ukphy4: <Generic IEEE 802.3u media interface> PHY 4 on miibus4
    ukphy4:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    arge0: Ethernet address: 62:73:64:10:0a:9a
    arge1: <Atheros AR71xx built-in ethernet interface> at mem 0x1a000000-0x1a000fff irq 3 on nexus0
    arge1: finishing attachment, phymask 0000, proxy null 
    arge1: Ethernet address: 62:73:64:9f:a2:81
    ath0: Vendor=0x168c, Device=0x0035
    ath0: Vendor=0x168c, Device=0x0035
    ath0: <Atheros AR933x> at mem 0x18100000-0x1811ffff irq 0 on nexus0
    ath0: eeprom @ 0x1fff0000 (16384 bytes)
    ath0: eeprom data @ 0xbfff0000
    ar9300_set_stub_functions: setting stub functions
    ar9300_set_stub_functions: setting stub functions
    Bootstrap clock 40MHz
    ar9300_attach: calling ar9300_hw_attach
    ar9300_hw_attach: calling ar9300_eeprom_attach
    ar9300_flash_map: unimplemented for now
    Restoring Cal data from DRAM
    ar9300_hw_attach: ar9300_eeprom_attach returned 0
    ath0: RX status length: 48
    ath0: RX buffer size: 4096
    ath0: TX descriptor length: 128
    ath0: TX status length: 36
    ath0: TX buffers per descriptor: 4
    ar9300_freebsd_setup_x_tx_desc: called, 0x0/0, 0x0/0, 0x0/0
    ath0: ath_edma_setup_rxfifo: type=0, FIFO depth = 16 entries
    ath0: ath_edma_setup_rxfifo: type=1, FIFO depth = 128 entries
    ath0: [HT] enabling HT modes
    ath0: [HT] enabling short-GI in 20MHz mode
    ath0: [HT] 1 stream STBC receive enabled
    ath0: [HT] 1 RX streams; 1 TX streams
    ath0: AR9330 mac 512.1 RF5110 phy 0.0
    ath0: 2GHz radio: 0x0000; 5GHz radio: 0x0000
    spi0: <AR71XX SPI> at mem 0x1f000000-0x1f00000f on nexus0
    spibus0: <spibus bus> on spi0
    mx25l0: <M25Pxx Flash Family> at cs 0 on spibus0
    mx25l0: w25q128, sector 65536 bytes, 256 sectors
    ar71xx_wdog0: <Atheros AR71XX watchdog timer> on nexus0
    Timecounters tick every 1.000 msec
    arswitch0port1: link state changed to DOWN
    arswitch0port2: link state changed to DOWN
    arswitch0port3: link state changed to DOWN
    arswitch0port4: link state changed to DOWN
    usbus0: 480Mbps High Speed USB v2.0
    ugen0.1: <Atheros> at usbus0
    uhub0: <Atheros EHCI root HUB, class 9/0, rev 2.00/1.00, addr 1> on usbus0
    map/rootfs.uncompress: GEOM_ULZMA image found
    map/rootfs.uncompress: 141 x 131072 blocks
    Root mount waiting for: usbus0
    uhub0: 1 port with 1 removable, self powered
    Trying to mount root from ufs:map/rootfs.uncompress []...
    warning: no time-of-day clock registered, system time will not be set accurately
    arswitch0port1: link state changed to UP
    Jun  8 19:54:50 init: login_getclass: unknown class 'daemon'
    *** Populating /var ..
    *** Loading configuration files ..
    *** Restoring from /dev/map/cfg .. 
    gunzip: unknown compression format
    1+0 records in
    1+0 records out
    0 blocks
    65536 bytes transferred in 0.090920 secs (720808 bytes/sec)
    *** Completed.
    *** setting up hostname
    *** Load kernel modules
    kldload: can't load bridgestp: File exists
    kldload: can't load if_bridge: No such file or directory
    kldload: can't load random: File exists
    *** bringing up loopback ..
    *** Starting networking via /etc/rc.d/base/net
    dev.ath.0.txq_mcastq_maxdepth: 512 -> 32
    sysctl: unknown oid 'dev.ath.1.txq_mcastq_maxdepth': No such file or directory
    *** Interface: arge0: start
    arge0: link state changed to DOWN
    *** Interface: arge0: done
    *** Interface: bridge0: start
    bridge0: Ethernet address: 6a:2d:09:14:62:29
    arge0: promiscuous mode enabled
    bridge0: link state changed to DOWN
    *** Interface: bridge0: done
    *** Default password/login databases ..
    *** inetd
    *** Done!
    
    FreeBSD/mips (freebsd-wifi-build) (ttyu0)
    
    login: root
    No home directory.
    Logging in with home = "/".
    ifconfi# ifconfig wlan0 create wlandev ath0 up
    wlan0: Ethernet address: c4:93:00:00:1d:bb
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    # ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    ath0: ath_edma_recv_proc_queue: handled npkts 0
    wlan0: link state changed to UP
    ifconfig wlan0 inet 172.30.3.94/22 
    # arp: 00:03:7f:0b:62:dc is using my IP address 172.30.3.94 on wlan0!
    ifconfig wlan0 inet 172.30.3.95/22
    # PING 172.30.0.21
    PING: not found
    # PING 172.30.0.2
    PING: not found
    # PING 172.30.0.2
    PING: not found
    # 
    # ^D
    FreeBSD/mips (freebsd-wifi-build) (ttyu0)
    
    login: ROOT
    Password:
    Login incorrect
    login: ^A^X^C
    login: 
    login: ROOT
    Password:
    Login incorrect
    login: ROOT
    Password:
    Login incorrect
    login: ü   
    
    U-Boot 1.1.4 (Feb  8 2013 - 11:41:32)
    
    AP121-2MB (ar9330) U-boot
    DRAM:  
    sri
    ar7240_ddr_initial_config(145): python ddr init
    ~
    [EOT]
    lucy# tip -115200 ucom1
    connected
    
    hXiT4þ
    Unknown command '' - try 'help'
    ar7240> ü
    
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
    ## Booting image at 9f050000 ...
       Image Name:   FreeBSD
       Created:      2013-06-26   4:47:37 UTC
       Image Type:   MIPS Linux Kernel Image (lzma compressed)
       Data Size:    1277645 Bytes =  1.2 MB
       Load Address: 80050000
       Entry Point:  80050100
       Verifying Checksum at 0x9f050040 ...OK
       Uncompressing Kernel Image ... OK
    No initrd
    ## Transferring control to Linux (at address 80050100) ...
    ## Giving linux memsize in bytes, 67108864
    
    Starting kernel ...
    
    CPU platform: Atheros AR9330 rev 1
    CPU Frequency=400 MHz
    CPU DDR Frequency=400 MHz
    CPU AHB Frequency=200 MHz
    platform frequency: 400000000
    CPU reference clock: 40 MHz
    arguments: 
      a0 = 00000003
      a1 = a3f77fb0
      a2 = a3f783d0
      a3 = 00000010
    Cmd line:argv is invalid
    Environment:
    envp is invalid
    Cache info:
      picache_stride    = 4096
      picache_loopcount = 16
      pdcache_stride    = 4096
      pdcache_loopcount = 8
    cpu0: MIPS Technologies processor v116.147
      MMU: Standard TLB, 16 entries
      L1 i-cache: 4 ways of 512 sets, 32 bytes per line
      L1 d-cache: 4 ways of 256 sets, 32 bytes per line
      Config1=0x9ee3519e<PerfCount,WatchRegs,MIPS16,EJTAG>
      Config3=0x20
    KDB: debugger backends: ddb
    KDB: current backend: ddb
    Copyright (c) 1992-2013 The FreeBSD Project.
    Copyright (c) 1979, 1980, 1983, 1986, 1988, 1989, 1991, 1992, 1993, 1994
            The Regents of the University of California. All rights reserved.
    FreeBSD is a registered trademark of The FreeBSD Foundation.
    FreeBSD 10.0-CURRENT #15 r252181:252237M: Wed Dec 31 16:00:00 PST 1969
        adrian@dummy:/usr/home/adrian/work/freebsd/svn/obj/mipseb/mips.mips/usr/home/adrian/work/freebsd/svn/src/sys/CARAMBOLA2 mips
    gcc version 4.2.1 20070831 patched [FreeBSD]
    real memory  = 67108864 (65536K bytes)
    avail memory = 59002880 (56MB)
    random device not loaded; using insecure entropy
    nexus0: <MIPS32 root nexus>
    clock0: <Generic MIPS32 ticker> on nexus0
    Timecounter "MIPS32" frequency 200000000 Hz quality 800
    Event timer "MIPS32" frequency 200000000 Hz quality 800
    argemdio0: <Atheros AR71xx built-in ethernet interface, MDIO controller> at mem 0x1a000000-0x1a000fff on nexus0
    mdio0: <MDIO> on argemdio0
    mdioproxy0: <MII/MDIO proxy, MDIO side> on mdio0
    arswitch0: <Atheros AR7240 Ethernet Switch> on mdio0
    miibus0: <MII bus> on arswitch0
    ukphy0: <Generic IEEE 802.3u media interface> PHY 0 on miibus0
    ukphy0:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    miibus1: <MII bus> on arswitch0
    ukphy1: <Generic IEEE 802.3u media interface> PHY 1 on miibus1
    ukphy1:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    miibus2: <MII bus> on arswitch0
    ukphy2: <Generic IEEE 802.3u media interface> PHY 2 on miibus2
    ukphy2:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    miibus3: <MII bus> on arswitch0
    ukphy3: <Generic IEEE 802.3u media interface> PHY 3 on miibus3
    ukphy3:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    etherswitch0: <Switch controller> on arswitch0
    mdio1: <MDIO> on arswitch0
    mdioproxy1: <MII/MDIO proxy, MDIO side> on mdio1
    apb0 at irq 4 on nexus0
    uart0: <ar933x> on apb0
    uart0: console (115200,n,8,1)
    gpio0: <Atheros AR71XX GPIO driver> on apb0
    gpio0: [GIANT-LOCKED]
    gpio0: function_set: 0x0
    gpio0: function_clear: 0x0
    gpio0: gpio pinmask=0x1803
    gpioc0: <GPIO controller> on gpio0
    gpiobus0: <GPIO bus> on gpio0
    gpioled0: <GPIO led> at pin(s) 0 on gpiobus0
    gpioled1: <GPIO led> at pin(s) 1 on gpiobus0
    ehci0: <AR71XX Integrated USB 2.0 controller> at mem 0x1b000100-0x1bffffff irq 1 on nexus0
    usbus0: set host controller mode
    usbus0: EHCI version 1.0
    usbus0: set host controller mode
    usbus0 on ehci0
    arge0: <Atheros AR71xx built-in ethernet interface> at mem 0x19000000-0x19000fff irq 2 on nexus0
    miiproxy0: <MII/MDIO proxy, MII side> on arge0
    miiproxy0: attached to target mdio1
    arge0: finishing attachment, phymask 0010, proxy set 
    miibus4: <MII bus> on miiproxy0
    ukphy4: <Generic IEEE 802.3u media interface> PHY 4 on miibus4
    ukphy4:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
    arge0: Ethernet address: 62:73:64:c0:3a:3d
    arge1: <Atheros AR71xx built-in ethernet interface> at mem 0x1a000000-0x1a000fff irq 3 on nexus0
    arge1: finishing attachment, phymask 0000, proxy null 
    arge1: Ethernet address: 62:73:64:68:88:bc
    ath0: Vendor=0x168c, Device=0x0035
    ath0: Vendor=0x168c, Device=0x0035
    ath0: <Atheros AR933x> at mem 0x18100000-0x1811ffff irq 0 on nexus0
    ath0: eeprom @ 0x1fff0000 (16384 bytes)
    ath0: eeprom data @ 0xbfff0000
    ar9300_set_stub_functions: setting stub functions
    ar9300_set_stub_functions: setting stub functions
    Bootstrap clock 40MHz
    ar9300_attach: calling ar9300_hw_attach
    ar9300_hw_attach: calling ar9300_eeprom_attach
    ar9300_flash_map: unimplemented for now
    Restoring Cal data from DRAM
    ar9300_hw_attach: ar9300_eeprom_attach returned 0
    ath0: RX status length: 48
    ath0: RX buffer size: 4096
    ath0: TX descriptor length: 128
    ath0: TX status length: 36
    ath0: TX buffers per descriptor: 4
    ar9300_freebsd_setup_x_tx_desc: called, 0x0/0, 0x0/0, 0x0/0
    ath0: ath_edma_setup_rxfifo: type=0, FIFO depth = 16 entries
    ath0: ath_edma_setup_rxfifo: type=1, FIFO depth = 128 entries
    ath0: [HT] enabling HT modes
    ath0: [HT] enabling short-GI in 20MHz mode
    ath0: [HT] 1 stream STBC receive enabled
    ath0: [HT] 1 RX streams; 1 TX streams
    ath0: AR9330 mac 512.1 RF5110 phy 0.0
    ath0: 2GHz radio: 0x0000; 5GHz radio: 0x0000
    spi0: <AR71XX SPI> at mem 0x1f000000-0x1f00000f on nexus0
    spibus0: <spibus bus> on spi0
    mx25l0: <M25Pxx Flash Family> at cs 0 on spibus0
    mx25l0: w25q128, sector 65536 bytes, 256 sectors
    ar71xx_wdog0: <Atheros AR71XX watchdog timer> on nexus0
    Timecounters tick every 1.000 msec
    arswitch0port1: link state changed to DOWN
    arswitch0port2: link state changed to DOWN
    arswitch0port3: link state changed to DOWN
    arswitch0port4: link state changed to DOWN
    usbus0: 480Mbps High Speed USB v2.0
    ugen0.1: <Atheros> at usbus0
    uhub0: <Atheros EHCI root HUB, class 9/0, rev 2.00/1.00, addr 1> on usbus0
    map/rootfs.uncompress: GEOM_ULZMA image found
    map/rootfs.uncompress: 141 x 131072 blocks
    Root mount waiting for: usbus0
    uhub0: 1 port with 1 removable, self powered
    Trying to mount root from ufs:map/rootfs.uncompress []...
    warning: no time-of-day clock registered, system time will not be set accurately
    arswitch0port1: link state changed to UP
    Jun  8 19:54:50 init: login_getclass: unknown class 'daemon'
    *** Populating /var ..
    *** Loading configuration files ..
    *** Restoring from /dev/map/cfg .. 
    gunzip: unknown compression format
    1+0 records in
    1+0 records out
    0 blocks
    65536 bytes transferred in 0.090925 secs (720770 bytes/sec)
    *** Completed.
    *** setting up hostname
    *** Load kernel modules
    kldload: can't load bridgestp: File exists
    kldload: can't load if_bridge: No such file or directory
    kldload: can't load random: File exists
    *** bringing up loopback ..
    *** Starting networking via /etc/rc.d/base/net
    dev.ath.0.txq_mcastq_maxdepth: 512 -> 32
    sysctl: unknown oid 'dev.ath.1.txq_mcastq_maxdepth': No such file or directory
    *** Interface: arge0: start
    arge0: link state changed to DOWN
    *** Interface: arge0: done
    *** Interface: bridge0: start
    bridge0: Ethernet address: 02:21:1d:a7:99:33
    arge0: promiscuous mode enabled
    bridge0: link state changed to DOWN
    *** Interface: bridge0: done
    *** Default password/login databases ..
    *** inetd
    *** Done!
    
    FreeBSD/mips (freebsd-wifi-build) (ttyu0)
    
    login: root

```