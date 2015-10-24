#Introduction

The Broadcom HND (Home Networking Division) device family consists of SoCs and host-connected chipsets based on a common set of Broadcom IP cores connected via a standard SoC interconnect/bus. When used as a host-connected PCI(e) device, the HND chipset's PCI core is configured to operate as a PCI device, bridging PCI MMIO to the SoC's internal address space.

Earlier HND chipsets used Sonics Silicon on-chip interconnect IP, with IP blocks conforming to the OCP (Open Core Protocol) natively supported by Sonics' interconnect. Public documentation is sparse, but based on Sonics' public SEC filings of IP licensing agreements with Broadcom in [2003](http://www.sec.gov/Archives/edgar/data/1410629/000095013408000140/f32752a4exv10w18a.htm) and [2006](http://www.sec.gov/Archives/edgar/data/1410629/000089161807000590/f32752a1exv10w18b.htm), the devices are probably using the SiliconBackplane MicroNetwork and SonicsMX backplanes. Each core on the Sonics backplane vends a 4KB register block, containing device CSRs and per-core configuration (enable/reset/etc) registers.

Later HND chipsets adopted ARM's AMBA interconnect IP, with Broadcom [licensing ARM's PL301 AXI Interconect](http://www.sec.gov/Archives/edgar/data/1057997/000095010306001430/dp02727_6k.htm) and related IP. The IP cores used in earlier Sonics-based devices were adapted for compatibility with the new interconnect, with additional "wrapper" cores providing per-core device management functions in place of the core configuration registers used in the Sonics-based chipsets.

#Hardware Info

##Sonics Bus

##AMBA Bus

##Device Management Plugin (ARM PL-368)

In Broadcom's AMBA-based devices, the ARM PL-368 "Device Management Plugin" system IP provides:

- Wrapper cores that vend per-core device management register blocks.
- An enumeration ROM providing the list of cores, their AXI master port identifiers, and any interconnect-mapped memory regions associated with their slave port(s).

Documentation for the PL-368 is not publicly available; it has been [described by Broadcom engineers](https://lkml.org/lkml/2011/4/9/15) as being ARM's PL-368 "Device Management Plugin" system IP as included with the PL3xx/AMBA Designer tooling licened from ARM.

The only public reference by ARM to its existence appears to be a reference to a proprietary/non-public "NIC-301 Interconnect Device Management (PL368)" errata document, included with ARM's "CoreLink Controllers and Peripherals" engineering errata.

#References

The BCM440X appears to share common IP with Broadcom's Sonics-based BCM43xx hardware. The [BCM440X Programmer's Reference Guide](https://www.broadcom.com/collateral/pg/440X-PG02-R.pdf) documents the per-core configuration registers used in Sonics-based devices (providing core identification, control clocks, reset, etc), as well as PCI, SPROM, and DMA IP compatible (in part or in full) with HND BCM43xx devices.

The Linux b43 project published [reverse-engineered documentation](http://bcm-v4.sipsolutions.net/) covering Sonics-based BCM43xx hardware.

Broadcom has released drivers for various subsets of their BCM43xx hardware, often under different licenses, and with more or less documentation, register offsets/descriptions, etc. It can be helpful to review the different source drops for register constants and descriptive comments when investigating poor or undocumented components:

* Android [bcmhd](https://android.googlesource.com/kernel/common.git/+/bcmdhd-3.10/drivers/net/wireless/bcmdhd/)
* Linux [brcm80211 driver release](http://xref.plausible.coop/source/xref/linux-master/drivers/net/wireless/brcm80211/)
* Linux-staging [brcm80211 driver release](https://git.kernel.org/cgit/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/brcm80211?h=v2.6.37). This source release by Broadcom contains additional defines/constants, and more of the code is ISC-licensed.
* Broadcom's [WICED SDK](https://community.broadcom.com/community/wiced-wifi) includes support for some BCM43xx SoCs.

Additionally, the NetXtreme II BCM57xx 10Gb NIC appears to use (at least) the same/similar PCI IP core as Broadcom's BCM43xx chipsets; it may be worth reviewing the QLogic-contributed FreeBSD [bxe](http://xref.plausible.coop/source/xref/freebsd-11-current/sys/dev/bxe/) driver for details undocumented elsewhere.

Additionally, Linux also includes a non-Broadcom open-source driver, covering a different set (superset?) of supported hardware:

* [ssb (Sonics)](http://xref.plausible.coop/source/xref/linux-master/drivers/ssb/) bus driver.
* [bcma (AMBA)](http://xref.plausible.coop/source/xref/linux-master/drivers/bcma/) bus driver. This duplicates a fair bit of the ssb driver's code.
* [b43](http://xref.plausible.coop/source/xref/linux-master/drivers/net/wireless/b43/) reverse-engineered bcm43xx wifi driver.

For more general background information on SoC interconnects (and specifically, AMBA, Sonics, and OCP), [On-Chip Communication Architectures: System on Chip Interconnect](http://www.amazon.com/On-Chip-Communication-Architectures-Interconnect-Systems/dp/012373892X) is a decent (if light) source.