# Сведения о сервере

### Версия Ubuntu Server
``` bash
anyclaw@myserver:~$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 26.04 LTS
Release:        26.04
Codename:       resolute
```

### Дистрибутив
``` bash
anyclaw@myserver:~$ cat /etc/os-release
PRETTY_NAME="Ubuntu 26.04 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04 (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=resolute
LOGO=ubuntu-logo
```

### Версия ядра Linux
``` bash
anyclaw@myserver:~$ uname -r
7.0.0-27-generic
```

### # Полная информация о ядре и архитектуре
``` bash
anyclaw@myserver:~$ uname -a
Linux myserver 7.0.0-27-generic #27-Ubuntu SMP PREEMPT_DYNAMIC Thu Jun 18 19:13:49 UTC 2026 x86_64 GNU/Linux
```

### Имя компьютера
``` bash
anyclaw@myserver:~$ hostnamectl
  Static hostname: myserver
        Icon name: computer-laptop
          Chassis: laptop 💻
Chassis Asset Tag: No Asset Information
       Machine ID: 5cf0364e774c45d489212b150b60ef51
          Boot ID: 50804cc1b19142428505217fe31bf7b4
 Operating System: Ubuntu 26.04 LTS
           Kernel: Linux 7.0.0-27-generic
     Architecture: x86-64
  Hardware Vendor: Lenovo
   Hardware Model: Lenovo B590
     Hardware SKU: LENOVO_MT_2020
 Firmware Version: H9ET81WW(1.18)
    Firmware Date: Thu 2013-12-05
     Firmware Age: 13y 2w 4d

anyclaw@myserver:~$ timedatectl
               Local time: Ср 2026-12-23 12:35:04 UTC
           Universal time: Ср 2026-12-23 12:35:04 UTC
                 RTC time: Ср 2026-12-23 12:35:04
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

### Подробная информация о CPU
``` bash
anyclaw@myserver:~$ lscpu
Architecture:                x86_64
  CPU op-mode(s):            32-bit, 64-bit
  Address sizes:             36 bits physical, 48 bits virtual
  Byte Order:                Little Endian
CPU(s):                      2
  On-line CPU(s) list:       0,1
Vendor ID:                   GenuineIntel
  Model name:                Intel(R) Pentium(R) CPU 2020M @ 2.40GHz
    CPU family:              6
    Model:                   58
    Thread(s) per core:      1
    Core(s) per socket:      2
    Socket(s):               1
    Stepping:                9
    CPU(s) scaling MHz:      56%
    CPU max MHz:             2400,0000
    CPU min MHz:             1200,0000
    BogoMIPS:                4789,16
    Flags:                   fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mm
                             x fxsr sse sse2 ss ht tm pbe syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts rep_go
                             od nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl est tm2
                             ssse3 cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic popcnt tsc_deadline_timer xsave lahf_lm cpui
                             d_fault epb pti ssbd ibrs ibpb stibp fsgsbase smep erms xsaveopt dtherm arat pln pts md_cle
                             ar flush_l1d
Caches (sum of all):
  L1d:                       64 KiB (2 instances)
  L1i:                       64 KiB (2 instances)
  L2:                        512 KiB (2 instances)
  L3:                        2 MiB (1 instance)
NUMA:
  NUMA node(s):              1
  NUMA node0 CPU(s):         0,1
Vulnerabilities:
  Gather data sampling:      Not affected
  Ghostwrite:                Not affected
  Indirect target selection: Not affected
  Itlb multihit:             KVM: Mitigation: VMX unsupported
  L1tf:                      Mitigation; PTE Inversion
  Mds:                       Mitigation; Clear CPU buffers; SMT disabled
  Meltdown:                  Mitigation; PTI
  Mmio stale data:           Not affected
  Old microcode:             Not affected
  Reg file data sampling:    Not affected
  Retbleed:                  Not affected
  Spec rstack overflow:      Not affected
  Spec store bypass:         Mitigation; Speculative Store Bypass disabled via prctl
  Spectre v1:                Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  Spectre v2:                Mitigation; Retpolines; IBPB conditional; IBRS_FW; STIBP disabled; RSB filling; PBRSB-eIBRS
                              Not affected; BHI Not affected
  Srbds:                     Not affected
  Tsa:                       Not affected
  Tsx async abort:           Not affected
  Vmscape:                   Mitigation; IBPB before exit to userspace

anyclaw@myserver:~$ grep -m 1 "model name" /proc/cpuinfo
model name      : Intel(R) Pentium(R) CPU 2020M @ 2.40GHz

anyclaw@myserver:~$ nproc
2
```

### Оперативная память
``` bash
anyclaw@myserver:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           5,2Gi       511Mi       4,3Gi       1,5Mi       641Mi       4,7Gi
Swap:          4,0Gi          0B       4,0Gi

anyclaw@myserver:~$ sudo dmidecode --type memory
[sudo: authenticate] Password:
# dmidecode 3.6
Getting SMBIOS data from sysfs.
SMBIOS 2.7 present.

Handle 0x000C, DMI type 16, 23 bytes
Physical Memory Array
        Location: System Board Or Motherboard
        Use: System Memory
        Error Correction Type: None
        Maximum Capacity: 16 GB
        Error Information Handle: Not Provided
        Number Of Devices: 2

Handle 0x000D, DMI type 17, 34 bytes
Memory Device
        Array Handle: 0x000C
        Error Information Handle: Not Provided
        Total Width: 64 bits
        Data Width: 64 bits
        Size: 2 GB
        Form Factor: SODIMM
        Set: None
        Locator: ChannelA-DIMM0
        Bank Locator: BANK 0
        Type: DDR3
        Type Detail: Synchronous
        Speed: 1333 MT/s
        Manufacturer: Samsung
        Serial Number: 96608582
        Asset Tag: 9876543210
        Part Number: M471B5773DH0-CH9
        Rank: Unknown
        Configured Memory Speed: 1333 MT/s

Handle 0x000E, DMI type 17, 34 bytes
Memory Device
        Array Handle: 0x000C
        Error Information Handle: Not Provided
        Total Width: 64 bits
        Data Width: 64 bits
        Size: 4 GB
        Form Factor: SODIMM
        Set: None
        Locator: ChannelB-DIMM0
        Bank Locator: BANK 2
        Type: DDR3
        Type Detail: Synchronous
        Speed: 1333 MT/s
        Manufacturer: Samsung
        Serial Number: 1531CA43
        Asset Tag: 9876543210
        Part Number: M471B5173BH0-CK0
        Rank: Unknown
        Configured Memory Speed: 1333 MT/s
```

### Диски
``` bash
anyclaw@myserver:~$ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
NAME                        SIZE TYPE FSTYPE      MOUNTPOINT MODEL
sda                       931,5G disk                        TOSHIBA MQ01ABD1
├─sda1                        1G part vfat        /boot/efi
├─sda2                        2G part ext4        /boot
└─sda3                    928,5G part LVM2_member
  └─ubuntu--vg-ubuntu--lv   100G lvm  ext4        /
sdb                           0B disk                        Card Reader
sr0                        1024M rom                         HL-DT-ST DVDRAM GTA0N

anyclaw@myserver:~$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              1,1G  1,5M  1,1G   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   98G   16G   77G  18% /
tmpfs                              2,6G     0  2,6G   0% /dev/shm
efivarfs                            72K   16K   52K  24% /sys/firmware/efi/efivars
none                               1,0M     0  1,0M   0% /run/credentials/systemd-journald.service
tmpfs                              2,6G     0  2,6G   0% /tmp
none                               1,0M     0  1,0M   0% /run/credentials/systemd-resolved.service
/dev/sda2                          2,0G  189M  1,7G  11% /boot
/dev/sda1                          1,1G  6,4M  1,1G   1% /boot/efi
none                               1,0M     0  1,0M   0% /run/credentials/systemd-networkd.service
none                               1,0M     0  1,0M   0% /run/credentials/getty@tty1.service
tmpfs                              530M  8,0K  530M   1% /run/user/1000

anyclaw@myserver:~$ sudo fdisk -l
Disk /dev/sda: 931,51 GiB, 1000204886016 bytes, 1953525168 sectors
Disk model: TOSHIBA MQ01ABD1
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: 1F17A268-438D-4AC1-BFF0-0DE679D878C2

Device       Start        End    Sectors   Size Type
/dev/sda1     2048    2203647    2201600     1G EFI System
/dev/sda2  2203648    6397951    4194304     2G Linux filesystem
/dev/sda3  6397952 1953521663 1947123712 928,5G Linux filesystem


Disk /dev/mapper/ubuntu--vg-ubuntu--lv: 100 GiB, 107374182400 bytes, 209715200 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes

anyclaw@myserver:~$ sudo lshw -class disk -class storage
  *-usb:1
       description: Mass storage device
       product: Flash Card Reader/Writer
       vendor: Generic
       physical id: 3
       bus info: usb@2:1.3
       logical name: scsi4
       version: 1.00
       serial: 058F63666435
       capabilities: usb-2.00 scsi emulated scsi-host
       configuration: driver=usb-storage maxpower=250mA speed=480Mbit/s
     *-disk
          description: SCSI Disk
          product: Card  Reader
          vendor: Multiple
          physical id: 0.0.0
          bus info: scsi@4:0.0.0
          logical name: /dev/sdb
          version: 1.00
          capabilities: removable
          configuration: logicalsectorsize=512 sectorsize=512
        *-medium
             physical id: 0
             logical name: /dev/sdb
  *-ide:0
       description: IDE interface
       product: 7 Series Chipset Family 4-port SATA Controller [IDE mode]
       vendor: Intel Corporation
       physical id: 1f.2
       bus info: pci@0000:00:1f.2
       logical name: scsi0
       version: 04
       width: 32 bits
       clock: 66MHz
       capabilities: ide pm isa_compat_mode pci_native_mode bus_master cap_list emulated
       configuration: driver=ata_piix latency=0
       resources: irq:19 ioport:1f0(size=8) ioport:3f6 ioport:170(size=8) ioport:376 ioport:3090(size=16) ioport:3080(size=16)
     *-disk
          description: ATA Disk
          product: TOSHIBA MQ01ABD1
          vendor: Toshiba
          physical id: 0.0.0
          bus info: scsi@0:0.0.0
          logical name: /dev/sda
          version: 4C
          serial: 17VLS5LQS
          size: 931GiB (1TB)
          capabilities: gpt-1.00 partitioned partitioned:gpt
          configuration: ansiversion=5 guid=1f17a268-438d-4ac1-bff0-0de679d878c2 logicalsectorsize=512 sectorsize=4096
  *-ide:1
       description: IDE interface
       product: 7 Series Chipset Family 2-port SATA Controller [IDE mode]
       vendor: Intel Corporation
       physical id: 1f.5
       bus info: pci@0000:00:1f.5
       logical name: scsi2
       version: 04
       width: 32 bits
       clock: 66MHz
       capabilities: ide pm pci_native_mode bus_master cap_list emulated
       configuration: driver=ata_piix latency=0
       resources: irq:19 ioport:30a8(size=8) ioport:30c4(size=4) ioport:30a0(size=8) ioport:30c0(size=4) ioport:3070(size=16) ioport:3060(size=16)
     *-cdrom
          description: DVD-RAM writer
          product: DVDRAM GTA0N
          vendor: HL-DT-ST
          physical id: 0.0.0
          bus info: scsi@2:0.0.0
          logical name: /dev/cdrom
          logical name: /dev/sr0
          version: LC00
          capabilities: removable audio cd-r cd-rw dvd dvd-r dvd-ram
          configuration: ansiversion=5 status=nodisc
```

### Материнская плата и BIOS
``` bash
anyclaw@myserver:~$ sudo dmidecode --type baseboard
# dmidecode 3.6
Getting SMBIOS data from sysfs.
SMBIOS 2.7 present.

Handle 0x0002, DMI type 2, 15 bytes
Base Board Information
        Manufacturer: LENOVO
        Product Name: 20206
        Version: 31900004 Std
        Serial Number: INVALID
        Asset Tag: Not Available
        Features:
                Board is a hosting board
                Board is replaceable
        Location In Chassis: Not Available
        Chassis Handle: 0x0000
        Type: Motherboard
        Contained Object Handles: 0

Handle 0x002C, DMI type 10, 6 bytes
On Board Device Information
        Type: Other
        Status: Disabled
        Description: IBM Embedded Security hardware

anyclaw@myserver:~$ sudo dmidecode --type bios
# dmidecode 3.6
Getting SMBIOS data from sysfs.
SMBIOS 2.7 present.

Handle 0x0000, DMI type 0, 24 bytes
BIOS Information
        Vendor: LENOVO
        Version: H9ET81WW(1.18)
        Release Date: 12/05/2013
        Address: 0xE0000
        Runtime Size: 128 kB
        ROM Size: 8 MB
        Characteristics:
                PCI is supported
                PNP is supported
                BIOS is upgradeable
                BIOS shadowing is allowed
                Boot from CD is supported
                Selectable boot is supported
                EDD is supported
                3.5"/720 kB floppy services are supported (int 13h)
                Print screen service is supported (int 5h)
                8042 keyboard services are supported (int 9h)
                Serial services are supported (int 14h)
                Printer services are supported (int 17h)
                CGA/mono video services are supported (int 10h)
                ACPI is supported
                USB legacy is supported
                BIOS boot specification is supported
                Targeted content distribution is supported
                UEFI is supported
        BIOS Revision: 1.18

Handle 0x002E, DMI type 13, 22 bytes
BIOS Language Information
        Language Description Format: Abbreviated
        Installable Languages: 7
                enUS
                frFR
                jaJP
                koKR
                zhCA
                zhCA
                ruRU
        Currently Installed Language: enUS
```

### Общая информация об оборудовании
``` bash
anyclaw@myserver:~$ sudo lshw -short
H/W path                 Device      Class          Description
===============================================================
                                     system         20206 (LENOVO_MT_2020)
/0                                   bus            20206
/0/5                                 processor      Intel(R) Pentium(R) CPU 2020M @ 2.40GHz
/0/5/7                               memory         32KiB L1 cache
/0/5/8                               memory         256KiB L2 cache
/0/5/9                               memory         2MiB L3 cache
/0/6                                 memory         32KiB L1 cache
/0/c                                 memory         6GiB System Memory
/0/c/0                               memory         2GiB SODIMM DDR3 Synchronous 1333 MHz (0,8 ns)
/0/c/1                               memory         4GiB SODIMM DDR3 Synchronous 1333 MHz (0,8 ns)
/0/0                                 memory         128KiB BIOS
/0/100                               bridge         3rd Gen Core processor DRAM Controller
/0/100/2                 /dev/fb0    display        3rd Gen Core processor Graphics Controller
/0/100/14                            bus            7 Series/C210 Series Chipset Family USB xHCI Host Controller
/0/100/14/0              usb1        bus            xHCI Host Controller
/0/100/14/1              usb3        bus            xHCI Host Controller
/0/100/16                            communication  7 Series/C216 Chipset Family MEI Controller #1
/0/100/1a                            bus            7 Series/C216 Chipset Family USB Enhanced Host Controller #2
/0/100/1a/1              usb2        bus            EHCI Host Controller
/0/100/1a/1/1                        bus            Integrated Rate Matching Hub
/0/100/1a/1/1/1          input7      multimedia     Integrated Camera: Integrated C
/0/100/1a/1/1/3          scsi4       storage        Flash Card Reader/Writer
/0/100/1a/1/1/3/0.0.0    /dev/sdb    disk           Card  Reader
/0/100/1a/1/1/3/0.0.0/0  /dev/sdb    disk
/0/100/1a/1/1/4                      generic        BCM43142A0
/0/100/1b                card0       multimedia     7 Series/C216 Chipset Family High Definition Audio Controller
/0/100/1b/0              input10     input          HDA Intel PCH Headphone
/0/100/1b/1              input11     input          HDA Intel PCH HDMI/DP,pcm=3
/0/100/1b/2              input9      input          HDA Intel PCH Mic
/0/100/1c                            bridge         7 Series/C216 Chipset Family PCI Express Root Port 1
/0/100/1c.1                          bridge         7 Series/C210 Series Chipset Family PCI Express Root Port 2
/0/100/1c.1/0            wlp2s0      network        BCM43142 802.11b/g/n
/0/100/1c.3                          bridge         7 Series/C216 Chipset Family PCI Express Root Port 4
/0/100/1c.3/0            enp3s0      network        RTL8111/8168/8211/8411 PCI Express Gigabit Ethernet Controller
/0/100/1d                            bus            7 Series/C216 Chipset Family USB Enhanced Host Controller #1
/0/100/1d/1              usb4        bus            EHCI Host Controller
/0/100/1d/1/1                        bus            Integrated Rate Matching Hub
/0/100/1f                            bridge         HM70 Express Chipset LPC Controller
/0/100/1f/0                          system         PnP device PNP0b00
/0/100/1f/1                          input          PnP device PNP0303
/0/100/1f/2                          generic        PnP device SYN0334
/0/100/1f.2              scsi0       storage        7 Series Chipset Family 4-port SATA Controller [IDE mode]
/0/100/1f.2/0.0.0        /dev/sda    disk           1TB TOSHIBA MQ01ABD1
/0/100/1f.2/0.0.0/1      /dev/sda1   volume         1074MiB Windows FAT volume
/0/100/1f.2/0.0.0/2      /dev/sda2   volume         2GiB EXT4 volume
/0/100/1f.2/0.0.0/3      /dev/sda3   volume         928GiB EFI partition
/0/100/1f.3                          bus            7 Series/C216 Chipset Family SMBus Controller
/0/100/1f.5              scsi2       storage        7 Series Chipset Family 2-port SATA Controller [IDE mode]
/0/100/1f.5/0.0.0        /dev/cdrom  disk           DVDRAM GTA0N
/1                                   power          45N1049
/2                                   power          45N1049
/3                       card29      multimedia     ThinkPadEC
/4                       input0      input          Lid Switch
/5                       input1      input          Sleep Button
/6                       input2      input          Power Button
/7                       input3      input          AT Translated Set 2 keyboard
/8                       input5      input          SynPS/2 Synaptics TouchPad
/9                       input6      input          ThinkPad Extra Buttons
/a                       input8      input          Video Bus
```

### Java
```bash
anyclaw@myserver:~$ java -version
openjdk version "21.0.11" 2026-04-21
OpenJDK Runtime Environment (build 21.0.11+10-1-26.04.2-Ubuntu)
OpenJDK 64-Bit Server VM (build 21.0.11+10-1-26.04.2-Ubuntu, mixed mode, sharing)

anyclaw@myserver:~$ javac -version
Command 'javac' not found, but can be installed with:
sudo apt install default-jdk                   # version 2:1.25-77, or
sudo apt install openjdk-25-jdk-headless       # version 25.0.3+9-2~26.04.2
sudo apt install ecj                           # version 3.35.0+eclipse4.29-2build1
sudo apt install openjdk-11-jdk-headless       # version 11.0.31+11-1ubuntu1~26.04.2
sudo apt install openjdk-17-crac-jdk-headless  # version 17.0.19+10-0ubuntu1~26.04.1
sudo apt install openjdk-17-jdk-headless       # version 17.0.19+10-1~26.04.2
sudo apt install openjdk-21-crac-jdk-headless  # version 21.0.11+10-0ubuntu1~26.04.1
sudo apt install openjdk-21-jdk-headless       # version 21.0.11+10-1~26.04.2
sudo apt install openjdk-25-crac-jdk-headless  # version 25.0.3+9-0ubuntu1~26.04.1
sudo apt install openjdk-26-jdk-headless       # version 26.0.1+8-2~26.04.2
sudo apt install openjdk-8-jdk-headless        # version 8u492-ga~us2-0ubuntu1~26.04.1

anyclaw@myserver:~$ which java
/usr/bin/java
anyclaw@myserver:~$ readlink -f "$(which java)"
/usr/lib/jvm/java-21-openjdk-amd64/bin/java

anyclaw@myserver:~$ update-alternatives --list java
/usr/lib/jvm/java-17-openjdk-amd64/bin/java
/usr/lib/jvm/java-21-openjdk-amd64/bin/java

anyclaw@myserver:~$ echo "$JAVA_HOME"

```

### Docker
``` bash
anyclaw@myserver:~$ docker --version
Docker version 29.6.1, build 8900f1d

anyclaw@myserver:~$ docker compose version
Docker Compose version v5.2.0

anyclaw@myserver:~$ systemctl status docker
● docker.service - Docker Application Container Engine
     Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-12-23 12:17:46 UTC; 25min ago
 Invocation: 742e55630bec4b8a99fe687deac510be
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 1686 (dockerd)
      Tasks: 11
     Memory: 127.8M (peak: 129.9M)
        CPU: 2.311s
     CGroup: /system.slice/docker.service
             └─1686 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

дек 23 12:17:44 myserver dockerd[1686]: time="2026-12-23T12:17:44.108070593Z" level=error msg="failed to validate image>
дек 23 12:17:44 myserver dockerd[1686]: time="2026-12-23T12:17:44.108275985Z" level=info msg="Deleting nftables IPv6 ru>
дек 23 12:17:44 myserver dockerd[1686]: time="2026-12-23T12:17:44.108070583Z" level=error msg="failed to validate image>
дек 23 12:17:45 myserver dockerd[1686]: time="2026-12-23T12:17:45.432338384Z" level=info msg="Loading containers: done."
дек 23 12:17:45 myserver dockerd[1686]: time="2026-12-23T12:17:45.478937305Z" level=info msg="Docker daemon" commit=8ec>
дек 23 12:17:45 myserver dockerd[1686]: time="2026-12-23T12:17:45.486993587Z" level=info msg="Initializing buildkit"
дек 23 12:17:46 myserver dockerd[1686]: time="2026-12-23T12:17:46.447461194Z" level=info msg="Completed buildkit initia>
дек 23 12:17:46 myserver dockerd[1686]: time="2026-12-23T12:17:46.470521204Z" level=info msg="Daemon has completed init>
дек 23 12:17:46 myserver dockerd[1686]: time="2026-12-23T12:17:46.470923766Z" level=info msg="API listen on /run/docker>
дек 23 12:17:46 myserver systemd[1]: Started docker.service - Docker Application Container Engine.

anyclaw@myserver:~$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

anyclaw@myserver:~$ docker ps -a
CONTAINER ID   IMAGE                          COMMAND                  CREATED        STATUS                      PORTS     NAMES
81547e46d8d5   itzg/minecraft-server:java17   "/image/scripts/start"   5 months ago   Exited (137) 5 months ago             mc-modded
39bc31b7eb20   itzg/minecraft-server:latest   "/image/scripts/start"   5 months ago   Exited (137) 5 months ago             doc-server-demo

anyclaw@myserver:~$ docker images
                                                                                                    i Info →   U  In Use
IMAGE                          ID             DISK USAGE   CONTENT SIZE   EXTRA
itzg/minecraft-server:java17   fe2af4c01735       1.16GB          332MB    U
itzg/minecraft-server:latest   45dfb63dcd91       1.23GB          341MB    U

anyclaw@myserver:~$ docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          2         2         2.395GB   0B (0%)
Containers      2         0         4.362MB   4.362MB (100%)
Local Volumes   0         0         0B        0B
Build Cache     0         0         0B        0B
```

### Другие интсрументы
``` bash
anyclaw@myserver:~$ git --version
git version 2.53.0

anyclaw@myserver:~$ curl --version
curl 8.18.0 (x86_64-pc-linux-gnu) libcurl/8.18.0 OpenSSL/3.5.5 zlib/1.3.1 brotli/1.2.0 zstd/1.5.7 libidn2/2.3.8 libpsl/0.21.2 libssh2/1.11.1 nghttp2/1.68.0 librtmp/2.3 mit-krb5/1.22.1 OpenLDAP/2.6.10
Release-Date: 2026-01-07, security patched: 8.18.0-1ubuntu2.1
Protocols: dict file ftp ftps gopher gophers http https imap imaps ipfs ipns ldap ldaps mqtt pop3 pop3s rtmp rtsp scp sftp smb smbs smtp smtps telnet tftp ws wss
Features: alt-svc AsynchDNS brotli GSS-API HSTS HTTP2 HTTPS-proxy IDN IPv6 Kerberos Largefile libz NTLM PSL SPNEGO SSL threadsafe TLS-SRP UnixSockets zstd

anyclaw@myserver:~$ wget --version
GNU Wget 1.25.0 built on linux-gnu.

-cares +digest -gpgme +https +ipv6 +iri +large-file -metalink +nls
+ntlm +opie +psl +ssl/gnutls

Wgetrc:
    /etc/wgetrc (system)
Locale:
    /usr/share/locale
Compile:
    gcc -DHAVE_CONFIG_H -DSYSTEM_WGETRC="/etc/wgetrc"
    -DLOCALEDIR="/usr/share/locale" -I. -I../../src -I../lib
    -I../../lib -Wdate-time -D_FORTIFY_SOURCE=3
    -I/usr/include/p11-kit-1 -DHAVE_LIBGNUTLS -DNDEBUG -g -O2
    -Werror=implicit-function-declaration -fno-omit-frame-pointer
    -mno-omit-leaf-frame-pointer
    -ffile-prefix-map=/build/wget-PpRkge/wget-1.25.0=. -flto=auto
    -ffat-lto-objects -fstack-protector-strong -fstack-clash-protection
    -Wformat -Werror=format-security -fcf-protection
    -fdebug-prefix-map=/build/wget-PpRkge/wget-1.25.0=/usr/src/wget-1.25.0-2ubuntu4
    -DNO_SSLv2
Link:
    gcc -I/usr/include/p11-kit-1 -DHAVE_LIBGNUTLS -DNDEBUG -g -O2
    -Werror=implicit-function-declaration -fno-omit-frame-pointer
    -mno-omit-leaf-frame-pointer
    -ffile-prefix-map=/build/wget-PpRkge/wget-1.25.0=. -flto=auto
    -ffat-lto-objects -fstack-protector-strong -fstack-clash-protection
    -Wformat -Werror=format-security -fcf-protection
    -fdebug-prefix-map=/build/wget-PpRkge/wget-1.25.0=/usr/src/wget-1.25.0-2ubuntu4
    -DNO_SSLv2 -Wl,-Bsymbolic-functions
    -Wl,--package-metadata=%7B%22type%22:%22deb%22%2C%22os%22:%22ubuntu%22%2C%22name%22:%22wget%22%2C%22version%22:%221.25.0-2ubuntu4%22%2C%22architecture%22:%22amd64%22%7D
    -flto=auto -ffat-lto-objects -Wl,-z,relro -Wl,-z,now -lpcre2-8
    -luuid -lidn2 -lnettle -lgnutls -lz -lpsl ../lib/libgnu.a

Copyright (C) 2015 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later
<http://www.gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Originally written by Hrvoje Niksic <hniksic@xemacs.org>.
Please send bug reports and questions to <bug-wget@gnu.org>.

anyclaw@myserver:~$ python3 --version
Python 3.14.4

anyclaw@myserver:~$ node --version
Command 'node' not found, but can be installed with:
sudo apt install nodejs

anyclaw@myserver:~$ npm --version
Command 'npm' not found, but can be installed with:
sudo apt install npm

anyclaw@myserver:~$ mvn --version
Command 'mvn' not found, but can be installed with:
sudo apt install maven
```

### Директории
``` bash
anyclaw@myserver:~$ tree -ah -L 3 ~
[4.0K]  /home/anyclaw
├── [ 15K]  .bash_history
├── [ 220]  .bash_logout
├── [3.7K]  .bashrc
├── [4.0K]  .cache
│   └── [   0]  motd.legal-displayed
├── [855K]  config.zip
├── [  20]  .lesshst
├── [4.0K]  .local
│   └── [4.0K]  share
│       └── [4.0K]  nano
├── [210M]  mods.zip
├── [ 807]  .profile
├── [4.0K]  .ssh
│   ├── [   0]  authorized_keys
│   ├── [ 978]  known_hosts
│   └── [ 142]  known_hosts.old
└── [1.4G]  world.zip

6 directories, 12 files

anyclaw@myserver:~$ sudo tree -L 2 -h /opt
[4.0K]  /opt
├── [4.0K]  containerd
│   ├── [4.0K]  bin
│   └── [4.0K]  lib
└── [4.0K]  minecraft
    ├── [4.0K]  create-server
    ├── [4.0K]  doc-server
    └── [4.0K]  server

8 directories, 0 files

anyclaw@myserver:~$ sudo tree -L 2 -h /srv
[4.0K]  /srv

0 directories, 0 files

anyclaw@myserver:~$ sudo tree -L 2 -h /varsudo tree -L 2 -h /var
/varsudo  [error opening dir]
tree  [error opening dir]
[4.0K]  /var
├── [4.0K]  backups
│   ├── [ 60K]  alternatives.tar.0
│   ├── [2.9K]  alternatives.tar.1.gz
│   ├── [2.6K]  alternatives.tar.2.gz
│   ├── [ 46K]  apt.extended_states.0
│   ├── [5.0K]  apt.extended_states.1.gz
│   ├── [5.0K]  apt.extended_states.2.gz
│   ├── [   0]  dpkg.arch.0
│   ├── [  32]  dpkg.arch.1.gz
│   ├── [  32]  dpkg.arch.2.gz
│   ├── [  32]  dpkg.arch.3.gz
│   ├── [1.4K]  dpkg.diversions.0
│   ├── [ 294]  dpkg.diversions.1.gz
│   ├── [ 294]  dpkg.diversions.2.gz
│   ├── [ 294]  dpkg.diversions.3.gz
│   ├── [ 213]  dpkg.statoverride.0
│   ├── [ 162]  dpkg.statoverride.1.gz
│   ├── [ 162]  dpkg.statoverride.2.gz
│   ├── [ 162]  dpkg.statoverride.3.gz
│   ├── [778K]  dpkg.status.0
│   ├── [195K]  dpkg.status.1.gz
│   ├── [194K]  dpkg.status.2.gz
│   └── [188K]  dpkg.status.3.gz
├── [4.0K]  cache
│   ├── [4.0K]  adduser
│   ├── [4.0K]  apparmor
│   ├── [4.0K]  app-info
│   ├── [4.0K]  apt
│   ├── [4.0K]  debconf
│   ├── [4.0K]  fwupd
│   ├── [4.0K]  fwupdmgr
│   ├── [4.0K]  ldconfig
│   ├── [4.0K]  man
│   ├── [ 216]  motd-news
│   ├── [4.0K]  PackageKit
│   ├── [4.0K]  pollinate
│   ├── [4.0K]  private
│   ├── [4.0K]  snapd
│   └── [4.0K]  swcatalog
├── [4.0K]  crash
│   └── [   0]  kdump_lock
├── [4.0K]  lib
│   ├── [  18]  app-info -> /var/lib/swcatalog
│   ├── [4.0K]  apport
│   ├── [4.0K]  apt
│   ├── [4.0K]  ca-certificates-java
│   ├── [4.0K]  chrony
│   ├── [4.0K]  cloud
│   ├── [4.0K]  command-not-found
│   ├── [4.0K]  containerd
│   ├── [4.0K]  dbus
│   ├── [4.0K]  dhcp
│   ├── [4.0K]  dhcpcd
│   ├── [4.0K]  dkms
│   ├── [4.0K]  docker
│   ├── [4.0K]  dpkg
│   ├── [4.0K]  dracut
│   ├── [4.0K]  fwupd
│   ├── [4.0K]  git
│   ├── [4.0K]  grub
│   ├── [4.0K]  ieee-data
│   ├── [4.0K]  iscsi
│   ├── [4.0K]  kdump
│   ├── [4.0K]  landscape
│   ├── [4.0K]  libuuid
│   ├── [4.0K]  logrotate
│   ├── [4.0K]  man-db
│   ├── [4.0K]  misc
│   ├── [4.0K]  os-prober
│   ├── [4.0K]  PackageKit
│   ├── [4.0K]  pam
│   ├── [4.0K]  plymouth
│   ├── [4.0K]  private
│   ├── [4.0K]  python
│   ├── [4.0K]  sgml-base
│   ├── [ 114]  shells.state
│   ├── [4.0K]  shim-signed
│   ├── [4.0K]  snapd
│   ├── [4.0K]  sudo
│   ├── [4.0K]  swcatalog
│   ├── [4.0K]  systemd
│   ├── [4.0K]  tpm
│   ├── [4.0K]  tpm2-tss
│   ├── [4.0K]  ubuntu-advantage
│   ├── [4.0K]  ubuntu-drivers-common
│   ├── [4.0K]  ubuntu-release-upgrader
│   ├── [4.0K]  ucf
│   ├── [4.0K]  udisks2
│   ├── [4.0K]  unattended-upgrades
│   ├── [4.0K]  update-manager
│   ├── [4.0K]  update-notifier
│   ├── [4.0K]  upower
│   ├── [4.0K]  usb_modeswitch
│   ├── [4.0K]  vim
│   ├── [4.0K]  xfsprogs
│   └── [4.0K]  xml-core
├── [4.0K]  local
├── [   9]  lock -> /run/lock
├── [4.0K]  log
│   ├── [9.2K]  alternatives.log
│   ├── [ 34K]  alternatives.log.1
│   ├── [   0]  apport.log
│   ├── [4.0K]  apt
│   ├── [ 83K]  auth.log
│   ├── [ 67K]  auth.log.1
│   ├── [ 85K]  bootstrap.log
│   ├── [   0]  btmp
│   ├── [   0]  btmp.1
│   ├── [4.0K]  chrony
│   ├── [ 94K]  cloud-init.log
│   ├── [4.7K]  cloud-init-output.log
│   ├── [4.0K]  dist-upgrade
│   ├── [ 85K]  dmesg
│   ├── [ 86K]  dmesg.0
│   ├── [ 23K]  dmesg.1.gz
│   ├── [ 23K]  dmesg.2.gz
│   ├── [ 23K]  dmesg.3.gz
│   ├── [ 24K]  dmesg.4.gz
│   ├── [ 59K]  dpkg.log
│   ├── [698K]  dpkg.log.1
│   ├── [4.0K]  installer
│   ├── [4.0K]  journal
│   ├── [304K]  kern.log
│   ├── [1.3M]  kern.log.1
│   ├── [4.0K]  landscape
│   ├── [285K]  lastlog
│   ├── [4.0K]  private
│   ├── [  39]  README -> ../../usr/share/doc/systemd/README.logs
│   ├── [944K]  syslog
│   ├── [2.9M]  syslog.1
│   ├── [4.0K]  sysstat
│   ├── [   0]  ubuntu-advantage-apt-hook.log
│   ├── [4.0K]  unattended-upgrades
│   └── [ 11K]  wtmp
├── [4.0K]  mail
├── [4.0K]  opt
├── [   4]  run -> /run
├── [4.0K]  snap
├── [4.0K]  spool
│   ├── [4.0K]  cron
│   ├── [   7]  mail -> ../mail
│   └── [4.0K]  rsyslog
└── [4.0K]  tmp
    ├── [4.0K]  systemd-private-50804cc1b19142428505217fe31bf7b4-chrony.service-PEEtxH
    ├── [4.0K]  systemd-private-50804cc1b19142428505217fe31bf7b4-ModemManager.service-KMjGA9
    ├── [4.0K]  systemd-private-50804cc1b19142428505217fe31bf7b4-polkit.service-wdUGLB
    └── [4.0K]  systemd-private-50804cc1b19142428505217fe31bf7b4-systemd-logind.service-MqeTGz

97 directories, 51 files
```

### Майнкрафт серверы
``` bash
anyclaw@myserver:~$ sudo find /home /opt /srv /var \
>   -name "server.properties" 2>/dev/null
/opt/minecraft/server/server.properties
/opt/minecraft/doc-server/data/server.properties
/opt/minecraft/create-server/data/server.properties
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/23/fs/image/server.properties
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/78/fs/image/server.properties

anyclaw@myserver:~$ tree -ah -L 2 /opt/minecraft/server/
[4.0K]  /opt/minecraft/server/
├── [   2]  banned-ips.json
├── [   2]  banned-players.json
├── [ 157]  eula.txt
├── [4.0K]  .fabric
│   ├── [4.0K]  processedMods
│   ├── [4.0K]  remappedJars
│   └── [4.0K]  server
├── [175K]  fabric-server-mc.1.21.11-loader.0.19.1-launcher.1.1.1.jar
├── [4.0K]  libraries
│   ├── [4.0K]  at
│   ├── [4.0K]  com
│   ├── [4.0K]  commons-io
│   ├── [4.0K]  io
│   ├── [4.0K]  it
│   ├── [4.0K]  net
│   └── [4.0K]  org
├── [4.0K]  logs
│   ├── [1.2K]  2026-04-26-1.log.gz
│   ├── [ 794]  2026-04-26-2.log.gz
│   ├── [ 847]  2026-04-26-3.log.gz
│   ├── [1.7K]  2026-04-26-4.log.gz
│   ├── [1.1K]  2026-04-26-5.log.gz
│   ├── [ 972]  2026-04-26-6.log.gz
│   └── [3.2K]  latest.log
├── [4.0K]  mods
├── [   2]  ops.json
├── [1.7K]  server.properties
├── [ 210]  usercache.json
├── [4.0K]  versions
│   └── [4.0K]  1.21.11
├── [   2]  whitelist.json
└── [4.0K]  world
    ├── [4.0K]  advancements
    ├── [4.0K]  data
    ├── [4.0K]  datapacks
    ├── [4.0K]  DIM-1
    ├── [4.0K]  DIM1
    ├── [4.0K]  entities
    ├── [1.5K]  level.dat
    ├── [1.5K]  level.dat_old
    ├── [4.0K]  playerdata
    ├── [4.0K]  poi
    ├── [4.0K]  region
    ├── [   3]  session.lock
    └── [4.0K]  stats

28 directories, 18 files

anyclaw@myserver:~$ tree -ah -L 2 /opt/minecraft/doc-server/data/
[4.0K]  /opt/minecraft/doc-server/data/
├── [   2]  banned-ips.json
├── [   2]  banned-players.json
├── [4.0K]  .cache
│   └── [4.0K]  JNA
├── [4.0K]  cache
│   └── [4.0K]  c2me-dfc
├── [4.0K]  config
│   ├── [4.0K]  c2me
│   ├── [9.0K]  c2me.toml
│   ├── [4.0K]  chunky
│   └── [ 267]  lithium.properties
├── [  68]  eula.txt
├── [4.0K]  .fabric
│   ├── [ 12K]  processedMods
│   ├── [4.0K]  remappedJars
│   └── [4.0K]  server
├── [ 326]  .fabric-manifest.json
├── [175K]  fabric-server-mc.1.21.11-loader.0.19.3-launcher.1.1.1.jar
├── [ 117]  .install-fabric.env
├── [4.0K]  libraries
│   ├── [4.0K]  at
│   ├── [4.0K]  com
│   ├── [4.0K]  commons-io
│   ├── [4.0K]  io
│   ├── [4.0K]  it
│   ├── [4.0K]  net
│   └── [4.0K]  org
├── [4.0K]  logs
│   ├── [1.1K]  2026-06-26-1.log.gz
│   ├── [3.0K]  2026-06-26-2.log.gz
│   ├── [2.8K]  2026-06-26-3.log.gz
│   ├── [2.8K]  2026-06-26-4.log.gz
│   ├── [7.8K]  2026-06-26-5.log.gz
│   ├── [3.0K]  2026-06-26-6.log.gz
│   ├── [2.8K]  2026-06-30-1.log.gz
│   ├── [2.8K]  2026-06-30-2.log.gz
│   └── [ 11K]  latest.log
├── [4.0K]  mods
│   ├── [4.5M]  c2me-fabric-mc1.21.11-0.3.6.0.0.jar
│   ├── [347K]  Chunky-Fabric-1.4.55.jar
│   ├── [2.3M]  fabric-api-0.141.4+1.21.11.jar
│   └── [879K]  lithium-fabric-0.21.4+mc1.21.11.jar
├── [ 133]  ops.json
├── [  34]  .rcon-cli.env
├── [  37]  .rcon-cli.yaml
├── [1.7K]  server.properties
├── [ 210]  usercache.json
├── [4.0K]  versions
│   └── [4.0K]  1.21.11
├── [   2]  whitelist.json
└── [4.0K]  world
    ├── [4.0K]  advancements
    ├── [4.0K]  data
    ├── [4.0K]  datapacks
    ├── [4.0K]  DIM-1
    ├── [4.0K]  DIM1
    ├── [ 12K]  entities
    ├── [1.6K]  level.dat
    ├── [1.6K]  level.dat_old
    ├── [4.0K]  playerdata
    ├── [ 20K]  poi
    ├── [ 12K]  region
    ├── [   3]  session.lock
    ├── [4.0K]  stats
    └── [ 130]  .thanos

35 directories, 31 files

anyclaw@myserver:~$ tree -ah -L 2 /opt/minecraft/create-server/data/
[4.0K]  /opt/minecraft/create-server/data/
├── [   2]  banned-ips.json
├── [   2]  banned-players.json
├── [4.0K]  config
│   ├── [ 132]  abnormals_delight-common.toml
│   ├── [5.3K]  allurement-common.toml
│   ├── [1.3K]  appleskin-client.toml
│   ├── [ 425]  axesareweapons.json5
│   ├── [2.9K]  badoptimizations.txt
│   ├── [ 243]  bedbenefits.json
│   ├── [4.0K]  betterdeserttemples
│   ├── [ 602]  betterdeserttemples-forge-1_19.toml
│   ├── [3.3K]  betterdungeons-forge-1_19.toml
│   ├── [4.0K]  betterfortresses
│   ├── [ 456]  betterfortresses-forge-1_19.toml
│   ├── [ 120]  betterjungletemples-forge-1_19_2.toml
│   ├── [4.0K]  bettermineshafts
│   ├── [3.6K]  bettermineshafts-forge-1_19.toml
│   ├── [ 448]  betteroceanmonuments-forge-1_19.toml
│   ├── [4.0K]  betterstrongholds
│   ├── [ 793]  betterstrongholds-forge-1_19.toml
│   ├── [ 150]  bettertridents-common.toml
│   ├── [ 552]  bettertridents-server.toml
│   ├── [ 428]  betterwitchhuts-forge-1_19.toml
│   ├── [ 249]  blockrunner.json
│   ├── [ 603]  blueprint-common.toml
│   ├── [ 422]  canary.properties
│   ├── [6.9K]  carryon-common.toml
│   ├── [1.2K]  chalk-common.toml
│   ├── [ 636]  citadel-common.toml
│   ├── [ 166]  citresewn.json
│   ├── [ 637]  cofh_core-common.toml
│   ├── [ 851]  comforts-server.toml
│   ├── [ 452]  companion-common.toml
│   ├── [ 12K]  config
│   ├── [ 386]  connectiblechains-common.toml
│   ├── [4.0K]  CoroUtil
│   ├── [4.2K]  createaddition-common.toml
│   ├── [1.3K]  create_central_kitchen-common.toml
│   ├── [1.2K]  create-common.toml
│   ├── [ 985]  create_connected-common.toml
│   ├── [ 404]  create_jetpack-common.toml
│   ├── [ 958]  creeper_firework-common.toml
│   ├── [ 194]  curious-lanterns-common.toml
│   ├── [4.0K]  delightful-common.toml
│   ├── [3.3K]  easyanvils-server.toml
│   ├── [ 501]  ecologics-common.toml
│   ├── [ 268]  embeddium-mixins.properties
│   ├── [ 158]  endergetic-common.toml
│   ├── [ 573]  everycomp-common.toml
│   ├── [1.3K]  everycomp-wood_types.toml
│   ├── [4.2K]  farmersdelight-common.toml
│   ├── [ 353]  farmersrespite-common.toml
│   ├── [ 127]  fastpaintings-common.toml
│   ├── [1.3K]  ferritecore-mixin.toml
│   ├── [  80]  fluidlogged.json
│   ├── [ 299]  fml.toml
│   ├── [ 556]  forge-common.toml
│   ├── [ 627]  forge-resource-caching.toml
│   ├── [1.8K]  friendsandfoes.json
│   ├── [4.0K]  iceandfire
│   ├── [ 15K]  iceandfire-common.toml
│   ├── [2.3K]  icterine.yml
│   ├── [1015]  immediatelyfast.json
│   ├── [ 380]  kleeslabs-common.toml
│   ├── [ 238]  lootr-client.toml
│   ├── [6.1K]  lootr-common.toml
│   ├── [ 11K]  magnumtorch-server.toml
│   ├── [  79]  majruszlibrary.json
│   ├── [3.2K]  majruszsenchantments.json
│   ├── [ 104]  modernfix-common.toml
│   ├── [5.1K]  modernfix-mixins.properties
│   ├── [1.2K]  neapolitan-common.toml
│   ├── [ 389]  pehkui-common.toml
│   ├── [ 327]  polymorph-integrations.toml
│   ├── [ 73K]  quark-common.toml
│   ├── [ 328]  railways-common.toml
│   ├── [1.7K]  randomium-common.toml
│   ├── [ 436]  saturn-optimizations.toml
│   ├── [  17]  servertick.toml
│   ├── [ 227]  sliceanddice-common.toml
│   ├── [ 360]  sodium-extra.properties
│   ├── [ 116]  sophisticatedbackpacks-common.toml
│   ├── [7.1K]  sophisticatedcore-common.toml
│   ├── [4.0K]  statement
│   ├── [8.3K]  supplementaries-client.toml
│   ├── [ 19K]  supplementaries-common.toml
│   ├── [4.1K]  tetra.toml
│   ├── [3.4K]  torch_hit-common.toml
│   ├── [ 743]  trashslot-common.toml
│   ├── [ 442]  vmp.properties
│   ├── [1.1K]  voidtotem-common.toml
│   ├── [ 503]  watut-client.toml
│   ├── [ 135]  watut-common.toml
│   └── [4.0K]  YungsExtras
├── [4.0K]  configureddefaults
│   └── [ 957]  README.md
├── [4.0K]  crash-reports
│   ├── [7.0K]  crash-2026-06-30_18.09.01-fml.txt
│   ├── [7.0K]  crash-2026-06-30_18.13.30-fml.txt
│   ├── [7.0K]  crash-2026-06-30_18.17.50-fml.txt
│   ├── [7.6K]  crash-2026-06-30_18.26.29-fml.txt
│   ├── [7.0K]  crash-2026-06-30_18.44.18-fml.txt
│   └── [7.1K]  crash-2026-06-30_18.55.01-fml.txt
├── [4.0K]  debug
│   └── [4.0K]  generated_resource_pack
├── [4.0K]  defaultconfigs
├── [  68]  eula.txt
├── [ 180]  .forge-manifest.json
├── [4.0K]  libraries
│   ├── [4.0K]  com
│   ├── [4.0K]  commons-io
│   ├── [4.0K]  cpw
│   ├── [4.0K]  de
│   ├── [4.0K]  io
│   ├── [4.0K]  it
│   ├── [4.0K]  net
│   ├── [4.0K]  org
│   └── [4.0K]  trove
├── [4.0K]  localconfigs
├── [4.0K]  logs
│   ├── [ 30K]  2026-06-30-10.log.gz
│   ├── [3.5K]  2026-06-30-11.log.gz
│   ├── [ 65K]  2026-06-30-12.log.gz
│   ├── [3.5K]  2026-06-30-13.log.gz
│   ├── [4.1K]  2026-06-30-14.log.gz
│   ├── [4.1K]  2026-06-30-15.log.gz
│   ├── [4.6K]  2026-06-30-16.log.gz
│   ├── [4.1K]  2026-06-30-17.log.gz
│   ├── [4.6K]  2026-06-30-18.log.gz
│   ├── [4.6K]  2026-06-30-19.log.gz
│   ├── [ 22K]  2026-06-30-1.log.gz
│   ├── [4.4K]  2026-06-30-20.log.gz
│   ├── [4.9K]  2026-06-30-21.log.gz
│   ├── [ 847]  2026-06-30-22.log.gz
│   ├── [5.4K]  2026-06-30-23.log.gz
│   ├── [5.5K]  2026-06-30-24.log.gz
│   ├── [ 848]  2026-06-30-25.log.gz
│   ├── [7.1K]  2026-06-30-26.log.gz
│   ├── [7.1K]  2026-06-30-27.log.gz
│   ├── [1.8K]  2026-06-30-28.log.gz
│   ├── [7.1K]  2026-06-30-29.log.gz
│   ├── [ 24K]  2026-06-30-2.log.gz
│   ├── [7.2K]  2026-06-30-30.log.gz
│   ├── [7.2K]  2026-06-30-31.log.gz
│   ├── [6.9K]  2026-06-30-32.log.gz
│   ├── [3.9K]  2026-06-30-33.log.gz
│   ├── [ 23K]  2026-06-30-3.log.gz
│   ├── [ 22K]  2026-06-30-4.log.gz
│   ├── [ 697]  2026-06-30-5.log.gz
│   ├── [ 23K]  2026-06-30-6.log.gz
│   ├── [ 23K]  2026-06-30-7.log.gz
│   ├── [ 57K]  2026-06-30-8.log.gz
│   ├── [3.5K]  2026-06-30-9.log.gz
│   ├── [316K]  debug-1.log.gz
│   ├── [326K]  debug-2.log.gz
│   ├── [316K]  debug-3.log.gz
│   ├── [315K]  debug-4.log.gz
│   ├── [ 17K]  debug-5.log.gz
│   ├── [815K]  debug.log
│   └── [ 30K]  latest.log
├── [4.0K]  modernfix
│   └── [4.0K]  structureCacheV1
├── [ 20K]  mods
│   ├── [597K]  abnormals_delight-1.19.2-4.1.2.jar
│   ├── [ 85K]  AdditionalBanners-Forge-1.19.2-10.1.7.jar
│   ├── [ 80K]  advancementframes-1.19.2-2.0.0.jar
│   ├── [329K]  alloyed-1.19.2-v1.5a.jar
│   ├── [616K]  allurement-1.19.2-3.2.1.jar
│   ├── [ 36K]  alternate-current-mc1.19-1.7.0.jar
│   ├── [1.9M]  another_furniture-forge-1.19.2-2.1.4.jar
│   ├── [ 46K]  appleskin-forge-mc1.19-2.4.2.jar
│   ├── [ 17K]  aquatictorches-1.19-1.1.0.jar
│   ├── [546K]  architectury-6.6.92-forge.jar
│   ├── [253K]  ArmorStatues-v4.0.8-1.19.2-Forge.jar
│   ├── [258K]  async-locator-forge-1.19.2-1.3.0.jar
│   ├── [ 45K]  AutoRegLib-1.8.2-55.jar
│   ├── [176K]  AxesAreWeapons-1.7.3-forge-1.19.2.jar
│   ├── [411K]  BadOptimizations-2.1.4-1.19.1-19.2.jar
│   ├── [ 27K]  badpackets-forge-0.2.3.jar
│   ├── [307K]  balm-forge-1.19.2-4.6.0.jar
│   ├── [ 10K]  BedBenefits-Forge-1.19.2-9.2.5.jar
│   ├── [113K]  bedspreads-forge-6.0.0+1.19.2.jar
│   ├── [ 29K]  BeeFix-1.19-1.0.7.jar
│   ├── [189K]  bellsandwhistles-v0.4.4-1.19.2.jar
│   ├── [2.9M]  berry_good-1.19.2-6.1.0.jar
│   ├── [5.5K]  bettersafebed-forge-1.19-4.jar
│   ├── [218K]  betterstats-2.2.2+1.19.2.jar
│   ├── [ 86K]  BetterTridents-v4.0.2-1.19.2-Forge.jar
│   ├── [ 72K]  BlockRunner-v4.2.2-1.19.2-Forge.jar
│   ├── [969K]  blueprint-1.19.2-6.2.0.jar
│   ├── [6.7K]  BoatBreakFix-Universal-1.0.2.jar
│   ├── [338K]  boatload-1.19.2-4.2.2.jar
│   ├── [313K]  Bookshelf-Forge-1.19.2-16.3.20.jar
│   ├── [ 36K]  caelus-forge-1.19.2-3.0.0.6.jar
│   ├── [ 24K]  cakechomps-forge-6.0.0+1.19.2.jar
│   ├── [578K]  canary-mc1.19.2-0.3.3.jar
│   ├── [ 81K]  carpeted-1.19.2-1.8.jar
│   ├── [430K]  carryon-forge-1.19.2-2.1.2.23.jar
│   ├── [311K]  chalk-1.19.2-1.6.3.jar
│   ├── [ 12M]  Chimes-v2.0.1-1.19.2.jar
│   ├── [2.9M]  citadel-2.1.4-1.19.jar
│   ├── [198K]  CIT+Reforged+1.19.jar
│   ├── [1.2M]  clayworks-1.19.2-2.1.0.jar
│   ├── [ 15K]  clickadv-1.19.2-3.6.jar
│   ├── [9.8K]  clientcrafting-1.19.2-1.6.jar
│   ├── [1.1M]  cloth-config-8.3.134-forge.jar
│   ├── [ 19K]  Clumps-forge-1.19.2-9.0.0+14.jar
│   ├── [395K]  cobweb-forge-1.19.2-1.0.0.jar
│   ├── [1.5M]  cofh_core-1.19.2-10.3.1.48.jar
│   ├── [604K]  collective-1.19.2-7.64.jar
│   ├── [324K]  comforts-forge-6.0.7+1.19.2.jar
│   ├── [ 32K]  Companion-1.19.2-forge-3.1.3.jar
│   ├── [ 40K]  ConfiguredDefaults-v8.0.1-1.20.1-Forge.jar
│   ├── [1.0M]  connectedness-2.0.1a.jar
│   ├── [180K]  Connectible Chains-forge-1.19.2-2.1.4.jar
│   ├── [ 61K]  connectivity-1.19.2-4.6.jar
│   ├── [154K]  corn_delight-1.0.3-1.19.2.jar
│   ├── [ 60K]  coroutil-forge-1.19.2-1.3.6.jar
│   ├── [236K]  corpse-forge-1.19.2-1.0.17.jar
│   ├── [1.9M]  CraftPresence-2.5.2+1.19.2-forge.jar
│   ├── [ 15M]  create-1.19.2-0.5.1.i.jar
│   ├── [1.4M]  createaddition-1.19.2-1.2.3.jar
│   ├── [3.8M]  createbigcannons-5.6.0-mc.1.19.2-forge.jar
│   ├── [396K]  create_ca-2.1 - 1.19.2.jar
│   ├── [1.1M]  create_central_kitchen-1.19.2-for-create-0.5.1.f-1.3.11.c.jar
│   ├── [2.0M]  create-confectionery1.19.2_v1.0.9.jar
│   ├── [5.8M]  create_connected-0.8.2-mc1.19.2-all.jar
│   ├── [264K]  create_crystal_clear-0.2.1-1.19.2.jar
│   ├── [481K]  create_enchantment_industry-1.19.2-for-create-0.5.1.f-1.2.9.e.jar
│   ├── [248K]  create_factory-0.0.2-1.19.2.jar
│   ├── [777K]  createframed-1.19.2-1.4.5.1.jar
│   ├── [219K]  create_jetpack-forge-3.4.2.jar
│   ├── [219K]  create_power_loader-1.5.0-mc1.19.2.jar
│   ├── [ 37K]  creeper_firework-1.19.2-1.2.0.jar
│   ├── [ 24K]  cupboard-1.19.2-2.6.jar
│   ├── [282K]  curios-forge-1.19.2-5.1.6.4.jar
│   ├── [ 30K]  curiouslanterns-1.19.2-1.3.4.jar
│   ├── [187K]  customizableelytra-1.19.0-1.7.4.jar
│   ├── [253K]  cwb-forge-3.0.0+mc1.19.jar
│   ├── [ 18K]  DeathKnell-Forge-1.19.2-6.0.3.jar
│   ├── [930K]  Delightful-1.19.2-3.4.1.jar
│   ├── [ 31K]  despawningeggshatch-1.19.2-4.3.jar
│   ├── [829K]  do-a-barrel-roll-2.6.2+1.19.2-forge.jar
│   ├── [809K]  domesticationinnovation-1.6.1-1.19.2.jar
│   ├── [602K]  e4mc_minecraft-forge-5.2.1.jar
│   ├── [153K]  EasyAnvils-v4.0.11-1.19.2-Forge.jar
│   ├── [402K]  easy-villagers-forge-1.19.2-1.1.23.jar
│   ├── [1.7M]  ecologics-forge-1.19.2-2.1.11.jar
│   ├── [ 11K]  ElytraBombing-Forge-1.19.2-1.0.0.jar
│   ├── [ 86K]  elytraslot-forge-6.1.2+1.19.2.jar
│   ├── [ 43K]  ender_chested-1.19.1-1.1.0.jar
│   ├── [ 15M]  endergetic-1.19.2-4.0.0.jar
│   ├── [6.8K]  enderpearlswap-1.19.2-1.0.1.jar
│   ├── [ 80K]  Ender-Relay-1.19.2-Forge-1.1.0.jar
│   ├── [273K]  ends_delight-1.19.2-2.1.jar
│   ├── [9.9K]  Entity_Collision_FPS_Fix-forge-1.19-2.0.0.0.jar
│   ├── [2.2M]  everycomp-1.19.2-2.5.31.jar
│   ├── [ 27K]  extendedbonemeal-1.19.2-3.4.jar
│   ├── [258K]  extendedgears-2.1.1-1.19.2-0.5.1.f-forge.jar
│   ├── [4.5M]  fallingtrees-forge-0.12.3-1.19.2.jar
│   ├── [ 10K]  farmers-cutting-quark-1.0.0-1.19.jar
│   ├── [2.6M]  FarmersDelight-1.19.2-1.2.4.jar
│   ├── [482K]  FarmersRespite-1.19-2.0.jar
│   ├── [ 61K]  Fastload-Reforged-mc1.19.2-3.4.0.jar
│   ├── [299K]  fastpaintings-1.19-1.1.3.jar
│   ├── [9.9K]  fastportals-1.0.2-forge.jar
│   ├── [ 19K]  FastSuite-1.19.2-4.1.1.jar
│   ├── [114K]  ferritecore-5.0.3-forge.jar
│   ├── [185K]  feytweaks-1.19.2-1.2.6-all.jar
│   ├── [ 33K]  findme-3.1.0-forge.jar
│   ├── [ 14K]  FiveHead-1.19.2-2.0.2.jar
│   ├── [ 71K]  fluidlogged-1.2.0-forge-mc1.19.jar
│   ├── [ 38K]  forgeshot-1.0.jar
│   ├── [ 80K]  forgetmechunk-(forge)-mc1.19.2-0.0.1.jar
│   ├── [3.4M]  friendsandfoes-forge-mc1.19.2-3.0.6.jar
│   ├── [2.8M]  geckolib-forge-1.19-3.1.40.jar
│   ├── [6.1K]  GeckoLibOculusCompat-Forge-1.0.1.jar
│   ├── [8.5K]  glassbreaker-forge-1.4.0+1.18.2.jar
│   ├── [146K]  goldenhopper-1.2.8-1.19.jar
│   ├── [ 17K]  GPUTape-1.0.0-1.18-1.20.4.jar
│   ├── [ 38K]  grindstonesharpertools-1.19.2-3.5.jar
│   ├── [ 26K]  Highlighter-1.19.1-1.1.4.jar
│   ├── [ 15K]  horsestonks-forge-1.17+-1.0.1.jar
│   ├── [229K]  hourglass-1.19.1-1.2.1.1.jar
│   ├── [ 21M]  iceandfire-1.19.2-2.1.13-beta-3.jar
│   ├── [107K]  Iceberg-1.19.2-forge-1.1.4.jar
│   ├── [675K]  iChunUtil-1.19.2-Forge-1.0.3.jar
│   ├── [ 39K]  Icterine-forge-1.2.0.jar
│   ├── [ 48K]  infusion_table-1.2.0.jar
│   ├── [569K]  interiors-0.5.6+forge-mc1.19.2-build.105.jar
│   ├── [ 85K]  ItemLocks-Forge-1.19.2-1.3.8.jar
│   ├── [ 23K]  Item-Obliterator-Forge-1.19.2-2.2.1.jar
│   ├── [181K]  itlt-1.19.012-2.2.0.jar
│   ├── [ 18K]  iwtb-1.1.jar
│   ├── [ 33K]  justplayerheads-1.19.2-4.0.jar
│   ├── [ 32K]  KeepHeadNames-1.5.1-forge-1.19.jar
│   ├── [ 26K]  keepmysoiltilled-1.19.2-2.2.jar
│   ├── [413K]  Kiwi-1.19.2-forge-8.3.6.jar
│   ├── [284K]  kleeslabs-forge-1.19.2-12.3.0.jar
│   ├── [7.0M]  kotlinforforge-3.12.0-all.jar
│   ├── [ 90K]  labels-1.19.2-1.10.jar
│   ├── [ 15K]  lazydfu-1.19-1.0.2.jar
│   ├── [ 49K]  lightspeed-1.19.2-1.0.5.jar
│   ├── [ 12K]  logprot-1.19.2-1.9.jar
│   ├── [453K]  lootr-forge-1.19-0.4.29.76.jar
│   ├── [ 93K]  MagnumTorch-v4.2.3-1.19.2-Forge.jar
│   ├── [422K]  majrusz-library-forge-1.19.2-7.0.5-backport.1.jar
│   ├── [151K]  majruszs-enchantments-forge-1.19.2-1.10.7-backport.1.jar
│   ├── [ 41K]  Measurements-forge-1.19.2-1.3.1.jar
│   ├── [ 36K]  melody_forge_1.0.1_MC_1.19.2.jar
│   ├── [152K]  memoryleakfix-forge-1.17+-1.0.0.jar
│   ├── [387K]  miners_delight-1.19.2-1.1.2.jar
│   ├── [759K]  modernfix-forge-5.18.1+mc1.19.2.jar
│   ├── [9.5K]  mods_list.txt
│   ├── [ 92K]  molten_vents-1.19.2-2.0.8.jar
│   ├── [817K]  moonlight-1.19.2-2.3.7-forge.jar
│   ├── [100K]  mutil-1.19.2-5.2.0.jar
│   ├── [619K]  MyNethersDelight-1.19-1.7.jar
│   ├── [289K]  mysterious_mountain_lib-1.2.3-1.19.2.jar
│   ├── [4.4M]  neapolitan-1.19.2-4.1.0.jar
│   ├── [ 45K]  Necronomicon-Forge-1.4.2.jar
│   ├── [ 10K]  nerb-1.19.2-0.3-FORGE.jar
│   ├── [139K]  netherite_horse_armor-forge-1.19-1.0.4.jar
│   ├── [212K]  netherportalfix-forge-1.19-10.0.1.jar
│   ├── [6.9K]  NMPR-1.19.2-1.1.1.jar
│   ├── [200K]  NoChatReports-FORGE-1.19.2-v1.5.1.jar
│   ├── [ 41K]  noisium-1.0.2.jar
│   ├── [174K]  oauth-1.1.15-1.19.2.jar
│   ├── [487K]  observable-3.3.1.jar
│   ├── [124K]  omgourd-1.19.2-4.3.0.16.jar
│   ├── [ 11M]  pandalib-forge-0.4.2-1.19.2.jar
│   ├── [209K]  pattern_schematics-1.1.15+forge-1.19.2.jar
│   ├── [ 94K]  Paxi-1.19.2-Forge-3.0.1.jar
│   ├── [655K]  Pehkui-3.8.2+1.19.2-forge.jar
│   ├── [246K]  Placebo-1.19.2-7.4.0.jar
│   ├── [174K]  Placement+-1.19.2_1.0a.jar
│   ├── [159K]  pluto-mc1.19.2-0.0.9.jar
│   ├── [251K]  polymorph-forge-0.46.6+1.19.2.jar
│   ├── [ 47K]  potionbundles-1.19.1-1.6.jar
│   ├── [188K]  Projectiles-1.0.0-1.19.2-Forge.jar
│   ├── [386K]  PuzzlesLib-v4.4.3-1.19.2-Forge.jar
│   ├── [ 14M]  Quark-3.4-418.jar
│   ├── [ 40K]  radiantgear-forge-2.0.4+1.19.2.jar
│   ├── [ 79K]  randomium-1.19.2-1.22.jar
│   ├── [ 29K]  randomshulkercolours-1.19.2-3.2.jar
│   ├── [ 40K]  rare-ice-0.5.1.jar
│   ├── [ 14K]  rebind_narrator-forge-1.19.2-2.0.1.jar
│   ├── [3.2M]  rechiseled-1.1.6-forge-mc1.19.2.jar
│   ├── [652K]  rechiseledcreate-1.0.2-forge-mc1.19.jar
│   ├── [253K]  reforgium-1.0.12a.jar
│   ├── [2.4M]  Resourcify (1.19-1.19.2-forge)-1.6.0.jar
│   ├── [448K]  respiteful-1.1.2.c.jar
│   ├── [ 62K]  responsiveshields-2.3-mc1.18-19-20.x.jar
│   ├── [ 97K]  saturn-mc1.19.2-0.1.4.jar
│   ├── [ 25K]  scaffoldingdropsnearby-1.19.2-3.2.jar
│   ├── [614K]  servercore-1.3.2-1.19.2.jar
│   ├── [173K]  ServerTickReforged-1.19.2-0.0.2.jar
│   ├── [ 13K]  sit-1.19-1.3.3.jar
│   ├── [103K]  SizeShiftingPotions-forge-1.19.2-1.5.1.jar
│   ├── [996K]  sliceanddice-forge-2.4.0.jar
│   ├── [ 50K]  smarterfarmers-1.19.2-1.7.1.jar
│   ├── [ 29K]  snowballsfreezemobs-1.19.2-3.3.jar
│   ├── [162K]  SnowRealMagic-1.19.2-forge-6.5.4.jar
│   ├── [816K]  sophisticatedbackpacks-1.19.2-3.20.2.1035.jar
│   ├── [1.0M]  sophisticatedcore-1.19.2-0.6.4.730.jar
│   ├── [1.1M]  sophisticatedstorage-1.19.2-0.9.7.765.jar
│   ├── [2.8M]  spark-1.10.37-forge.jar
│   ├── [159K]  Statement-4.2.7+1.19.2-forge.jar
│   ├── [8.3M]  Steam_Rails-1.6.6+forge-mc1.19.2.jar
│   ├── [237K]  structure_layout_optimizer-forge-1.0.7.jar
│   ├── [4.9K]  SuggestionProviderFix-1.19-1.0.0.jar
│   ├── [ 19K]  superflatworldnoslimes-1.19.2-3.2.jar
│   ├── [202K]  supermartijn642configlib-1.1.8-forge-mc1.19.jar
│   ├── [491K]  supermartijn642corelib-1.1.18-forge-mc1.19.2.jar
│   ├── [ 14M]  supplementaries-1.19.2-2.4.20.jar
│   ├── [758K]  suppsquared-1.19.2-1.1.1.jar
│   ├── [3.4M]  tetra-1.19.2-5.6.0.jar
│   ├── [1.2M]  torch-hit-forge-1.19.2-7.0.0.jar
│   ├── [238K]  torchslabmod-1.19.2_v1.7.4.jar
│   ├── [277K]  trading_floor-1.1.3+forge-1.19.2.jar
│   ├── [1.0M]  UniLib-1.0.4+1.19.2-forge.jar
│   ├── [252K]  untitledduckmod-0.6.1-1.19.2-forge.jar
│   ├── [440K]  vmp-forge-mc1.19.2-0.2.0+beta.7.35-all.jar
│   ├── [7.8M]  voicechat-forge-1.19.2-2.5.26.jar
│   ├── [ 61K]  voidtotem-forge-1.19.2-2.1.0.jar
│   ├── [ 85K]  v_slab_compat-1.19.2-1.9.jar
│   ├── [159K]  watut-forge-1.19.2-1.0.14.jar
│   ├── [ 33K]  weakerspiderwebs-1.19.2-3.4.jar
│   ├── [832K]  woodworks-1.19.2-2.2.2.jar
│   ├── [383K]  xercapaint-1.19.2-1.0.2.jar
│   ├── [5.7K]  yeetusexperimentus-1.0.1-build.2+mc1.19.1.jar
│   ├── [286K]  YungsApi-1.19.2-Forge-3.8.10.jar
│   ├── [963K]  YungsBetterDesertTemples-1.19.2-Forge-2.2.2.jar
│   ├── [975K]  YungsBetterDungeons-1.19.2-Forge-3.2.2.jar
│   ├── [622K]  YungsBetterEndIsland-1.19.2-Forge-1.0.jar
│   ├── [1.2M]  YungsBetterJungleTemples-1.19.2-Forge-1.0.1.jar
│   ├── [267K]  YungsBetterMineshafts-1.19.2-Forge-3.2.1.jar
│   ├── [801K]  YungsBetterNetherFortresses-1.19.2-Forge-1.0.6.jar
│   ├── [1.4M]  YungsBetterOceanMonuments-1.19.2-Forge-2.1.1.jar
│   ├── [400K]  YungsBetterStrongholds-1.19.2-Forge-3.2.0.jar
│   ├── [236K]  YungsBetterWitchHuts-1.19.2-Forge-2.1.0.jar
│   ├── [370K]  YungsBridges-1.19.2-Forge-3.1.0.jar
│   ├── [397K]  YungsExtras-1.19.2-Forge-3.1.0.jar
│   └── [ 95K]  zume-1.1.4.jar
├── [ 105]  ops.json
├── [  23]  .rcon-cli.env
├── [  26]  .rcon-cli.yaml
├── [ 373]  run.bat
├── [  61]  .run-forge.env
├── [ 365]  run.sh
├── [1.2K]  server.properties
├── [ 107]  usercache.json
├── [  14]  user_jvm_args.txt
├── [  56]  usernamecache.json
├── [   2]  whitelist.json
└── [4.0K]  world
    ├── [4.0K]  advancements
    ├── [4.0K]  betterdeserttemples
    ├── [4.0K]  data
    ├── [4.0K]  datapacks
    ├── [4.0K]  DIM-1
    ├── [4.0K]  DIM1
    ├── [4.0K]  entities
    ├── [137K]  level.dat
    ├── [137K]  level.dat_old
    ├── [4.0K]  playerdata
    ├── [4.0K]  poi
    ├── [4.0K]  region
    ├── [4.0K]  serverconfig
    ├── [   3]  session.lock
    ├── [4.0K]  stats
    └── [4.0K]  Новый мир

45 directories, 388 files

anyclaw@myserver:~$ tree -ah -L 2 /var/lib/
[4.0K]  /var/lib/
├── [  18]  app-info -> /var/lib/swcatalog
├── [4.0K]  apport
│   └── [4.0K]  coredump
├── [4.0K]  apt
│   ├── [   0]  daily_lock
│   ├── [ 46K]  extended_states
│   ├── [ 12K]  lists
│   ├── [4.0K]  mirrors
│   └── [4.0K]  periodic
├── [4.0K]  ca-certificates-java
├── [4.0K]  chrony  [error opening dir]
├── [4.0K]  cloud
│   ├── [4.0K]  data
│   ├── [4.0K]  handlers
│   ├── [  44]  instance -> /var/lib/cloud/instances/iid-datasource-none
│   ├── [4.0K]  instances
│   ├── [4.0K]  scripts
│   ├── [4.0K]  seed
│   └── [4.0K]  sem
├── [4.0K]  command-not-found
│   ├── [3.6M]  commands.db
│   └── [3.2K]  commands.db.metadata
├── [4.0K]  containerd  [error opening dir]
├── [4.0K]  dbus
│   └── [  15]  machine-id -> /etc/machine-id
├── [4.0K]  dhcp
│   └── [   0]  dhclient.leases
├── [4.0K]  dhcpcd
├── [4.0K]  dkms
│   └── [4.0K]  broadcom-sta
├── [4.0K]  docker  [error opening dir]
├── [4.0K]  dpkg
│   ├── [4.0K]  alternatives
│   ├── [   6]  arch-native
│   ├── [ 91K]  available
│   ├── [   8]  cmethopt
│   ├── [1.4K]  diversions
│   ├── [1.5K]  diversions-old
│   ├── [144K]  info
│   ├── [   0]  lock
│   ├── [   0]  lock-frontend
│   ├── [4.0K]  parts
│   ├── [ 213]  statoverride
│   ├── [778K]  status
│   ├── [778K]  status-old
│   ├── [4.0K]  triggers
│   └── [4.0K]  updates
├── [4.0K]  dracut
│   ├── [4.0K]  console-setup-dir
│   └── [  36]  console-setup-files
├── [4.0K]  fwupd
│   ├── [4.0K]  metadata
│   ├── [ 44K]  pending.db
│   └── [4.0K]  pki
├── [4.0K]  git
├── [4.0K]  grub
│   ├── [4.0K]  esp
│   └── [4.0K]  ucf
├── [4.0K]  ieee-data
│   ├── [  28]  iab.csv -> /usr/share/ieee-data/iab.csv
│   ├── [  28]  iab.txt -> /usr/share/ieee-data/iab.txt
│   ├── [  32]  .lastupdate -> /usr/share/ieee-data/.lastupdate
│   ├── [  28]  mam.csv -> /usr/share/ieee-data/mam.csv
│   ├── [  28]  mam.txt -> /usr/share/ieee-data/mam.txt
│   ├── [  30]  oui36.csv -> /usr/share/ieee-data/oui36.csv
│   ├── [  30]  oui36.txt -> /usr/share/ieee-data/oui36.txt
│   ├── [  28]  oui.csv -> /usr/share/ieee-data/oui.csv
│   └── [  28]  oui.txt -> /usr/share/ieee-data/oui.txt
├── [4.0K]  iscsi
├── [4.0K]  kdump
│   ├── [4.0K]  initramfs-tools
│   ├── [ 37M]  initrd.img-7.0.0-27-generic
│   ├── [1.5K]  mem-7.0.0-14-generic
│   ├── [1.5K]  mem-7.0.0-27-generic
│   └── [   3]  size_initrd.img-7.0.0-27-generic
├── [4.0K]  landscape
│   ├── [   0]  .cleanup.user
│   └── [ 326]  landscape-sysinfo.cache
├── [4.0K]  libuuid
├── [4.0K]  logrotate
│   └── [1.0K]  status
├── [4.0K]  man-db
│   └── [   0]  auto-update
├── [4.0K]  misc
├── [4.0K]  os-prober
├── [4.0K]  PackageKit
│   └── [ 32K]  transactions.db
├── [4.0K]  pam
│   ├── [  76]  account
│   ├── [ 102]  auth
│   ├── [  71]  password
│   ├── [  34]  seen
│   ├── [ 115]  session
│   └── [  75]  session-noninteractive
├── [4.0K]  plymouth
├── [4.0K]  private  [error opening dir]
├── [4.0K]  python
│   └── [   0]  python3.14_installed
├── [4.0K]  sgml-base
│   ├── [ 159]  supercatalog
│   └── [ 159]  supercatalog.old
├── [ 114]  shells.state
├── [4.0K]  shim-signed
│   ├── [   0]  dkms-list
│   ├── [  41]  dkms-list.new
│   └── [4.0K]  mok
├── [4.0K]  snapd
│   ├── [4.0K]  apparmor
│   ├── [4.0K]  assertions
│   ├── [4.0K]  auto-import
│   ├── [4.0K]  cookie
│   ├── [4.0K]  dbus-1
│   ├── [4.0K]  desktop
│   ├── [4.0K]  environment
│   ├── [4.0K]  features
│   ├── [4.0K]  firstboot
│   ├── [4.0K]  hostfs
│   ├── [4.0K]  inhibit
│   ├── [4.0K]  lib
│   ├── [  86]  maintenance.json
│   ├── [4.0K]  snaps
│   ├── [4.0K]  ssl
│   ├── [5.5K]  state.json
│   ├── [   0]  state.lock
│   ├── [1.0K]  system-key
│   └── [4.0K]  void
├── [4.0K]  sudo
│   └── [4.0K]  lectured
├── [4.0K]  swcatalog
│   └── [4.0K]  yaml
├── [4.0K]  systemd
│   ├── [4.0K]  backlight
│   ├── [4.0K]  catalog
│   ├── [4.0K]  coredump
│   ├── [ 12K]  deb-systemd-helper-enabled
│   ├── [4.0K]  deb-systemd-user-helper-enabled
│   ├── [4.0K]  ephemeral-trees
│   ├── [4.0K]  linger
│   ├── [4.0K]  network
│   ├── [4.0K]  pstore
│   ├── [  32]  random-seed
│   ├── [4.0K]  rfkill
│   └── [4.0K]  timers
├── [4.0K]  tpm
├── [4.0K]  tpm2-tss
│   └── [4.0K]  system
├── [4.0K]  ubuntu-advantage
│   ├── [4.0K]  apt-esm
│   └── [3.4K]  status.json
├── [4.0K]  ubuntu-drivers-common
├── [4.0K]  ubuntu-release-upgrader
│   └── [   0]  release-upgrade-available
├── [4.0K]  ucf
│   ├── [4.0K]  cache
│   ├── [ 853]  hashfile
│   ├── [ 798]  hashfile.0
│   ├── [ 428]  registry
│   ├── [ 390]  registry.0
│   ├── [ 383]  registry.1
│   ├── [ 352]  registry.2
│   ├── [ 311]  registry.3
│   ├── [ 283]  registry.4
│   ├── [ 219]  registry.5
│   ├── [ 161]  registry.6
│   └── [ 105]  registry.7
├── [4.0K]  udisks2  [error opening dir]
├── [4.0K]  unattended-upgrades
├── [4.0K]  update-manager
├── [4.0K]  update-notifier
│   ├── [   0]  dpkg-run-stamp
│   ├── [   0]  fsck-at-reboot
│   ├── [4.0K]  package-data-downloads
│   ├── [ 558]  updates-available
│   └── [4.0K]  user.d
├── [4.0K]  upower
│   ├── [1.9K]  history-charge-45N1049-40-39925.dat
│   ├── [  25]  history-charge-generic_id.dat
│   ├── [6.7K]  history-rate-45N1049-40-39925.dat
│   ├── [  25]  history-rate-generic_id.dat
│   ├── [  50]  history-time-empty-45N1049-40-39925.dat
│   ├── [  25]  history-time-empty-generic_id.dat
│   ├── [4.4K]  history-time-full-45N1049-40-39925.dat
│   ├── [  25]  history-time-full-generic_id.dat
│   ├── [ 38K]  history-voltage-45N1049-40-39925.dat
│   └── [  25]  history-voltage-generic_id.dat
├── [4.0K]  usb_modeswitch
├── [4.0K]  vim
│   └── [4.0K]  addons
├── [4.0K]  xfsprogs
│   └── [   0]  xfs_scrub_all_media.stamp
└── [4.0K]  xml-core
    ├── [ 826]  catalog
    ├── [ 313]  polkitd
    └── [ 627]  xml-core

112 directories, 83 files