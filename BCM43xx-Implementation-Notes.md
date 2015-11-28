# Project Aims

Primary goals:

* Add support for the BCM4331 chipset used in more recent Apple/Mac hardware
* Facilitate future development for HND Broadcom hardware, including porting to Broadcom MIPS and ARM SoCs, 

Plan of attack:

* Add a bhnd(4) bus abstraction to which both siba(4) and bcma(4) will conform.
* Split siba(4) to separate the bus code from common Broadcom core drivers.
* Implement a new bcma(4) bus driver.
* Update bwn(4) to work with bcma(4), and add BCM4331 support.

# Background

The Broadcom HND (Home Networking Division) device family consists of SoCs and host-connected chipsets based on a common set of Broadcom IP cores connected via a standard SoC interconnect/bus. When used as a host-connected PCI(e) device, the HND chipset's PCI core is configured to operate as a PCI device, bridging PCI MMIO to the SoC's internal address space.

Earlier HND chipsets used Sonics Silicon on-chip interconnect IP, with IP blocks conforming to the OCP (Open Core Protocol) natively supported by Sonics' interconnect. Public documentation is sparse, but based on Sonics' public SEC filings of IP licensing agreements with Broadcom in [2003](http://www.sec.gov/Archives/edgar/data/1410629/000095013408000140/f32752a4exv10w18a.htm) and [2006](http://www.sec.gov/Archives/edgar/data/1410629/000089161807000590/f32752a1exv10w18b.htm), the devices are probably using the SiliconBackplane MicroNetwork and SonicsMX backplanes. Each core on the Sonics backplane vends a 4KB register block, containing device CSRs and per-core configuration (enable/reset/etc) registers.

Later HND chipsets adopted ARM's AMBA interconnect IP, with Broadcom [licensing ARM's PL301 AXI Interconect](http://www.sec.gov/Archives/edgar/data/1057997/000095010306001430/dp02727_6k.htm) and related IP. The IP cores used in earlier Sonics-based devices were adapted for compatibility with the new interconnect, with additional "wrapper" cores providing per-core device management functions in place of the core configuration registers used in the Sonics-based chipsets.

Refer to [BCM43xx BHND Hardware](https://github.com/landonf/freebsd/wiki/BCM43xx-BHND-Hardware) for additional hardware documentation / references.

# Implementation Strategy

This AMBA-based interconnect is now used in all HND SoCs and WiFi chipsets, including the BCM4331. My
goal is separate the bus enumeration/resource handling from the actual IP core drivers, abstracting away the minor differences between siba(4) and bcma(4).

I'll be testing primarily with the hardware I have on hand:

bcma(4) hardware:

* BCM4331
* BCM4360

siba(4) hardware (to test for regressions):

* BCM4318
* BCM4312

There is a partially complete MIPS Sentry5 port in the FreeBSD repository that relies on siba(4), but it was never finished, and as far as I know, is non-functional. My plan was to leave this untouched for now, but re-introducing support for Sentry5 (and adding support for later Broadcom MIPS/ARM SoCs) should be as easy as attaching an instance of bcma(4) or siba(4) to the device's nexus/simplebus.

## Bus Diagrams

### PCI-BCMA
                             PCI-BCMA SoftMAC
                                  bwn(4)

    .---------.  .-------.  .------.
    | bwn_pci |->| bcmab |->| bcma |
    '---------'  '-------'  '------'
         |                      |
      net80211        .---------'--.---------.
         |            v            v         v
         |       .---------..------------..-----.
         '------>| bwn_mac || bhnd_chipc || ... |
                 '---------''------------''-----'
                      |
                      v
                 .---------.
                 | bwn_phy |
                 '---------'



                            PCI-BCMA FullMAC
                                 bwf(4)
   
    .---------.  .-------.   .------.
    | bwf_pci |->| bcmab |-->| bcma |
    '---------'  '-------'   '------'
         |                       |
      net80211      .------------'-.--------------.---------.
         |          v              v              v         v
         |  .--------------..-------------..------------..-----.
         |->| bhnd_arm_cr4 || bhnd_socmem || bhnd_chipc || ... |
         |  '--------------''-------------''------------''-----'
         |                         ^
         '-------------------------'

### SoC-BCMA

One possible approach -- however, I'm not certain sure that it makes sense for
bwn/bwf to subsume cores on the bcma bus.

                 SoC-BCMA SoftMAC Example
                          bwn(4)

     .-----------.  .------.
     | simplebus |->| bcma |
     '-----------'  '------'
             .---------|-.-------.
             v           v      v
          .-----.------------.-----.
          | bwn | bhnd_chipc | ... |
          '-----'------------'-----'
             |
             v
         .-------.    .---------.
        ( bwn_mac )->(  bwn_phy  )
         '-------'    '---------'


                     PCI-BCMA FullMAC
                          bwf(4)

     .-----------.  .------.
     | simplebus |->| bcma |
     '-----------'  '------'
                       |
           .--------.----------.
           v        v          v
        .-----.-------------.-----.
        | bmf | bhnd_chipc  | ... |
        '-----'-------------'-----'
           |-----------------.
           v                 v
        .--------------.   .------------.
       (  bhnd_arm_cr4  ) (  bhnd_socmem )
        '--------------'   '------------'
