# NVMe compatibility patch

This package adapts the Windows ARM64 NVMe driver's DMA allocations and PRP
list cache maintenance to the Pi 5's noncoherent PCIe interface. It can bind
to a selected PCI controller or the standard NVMe PCI class.

The patch recipe requires an original Microsoft ARM64 `stornvme.sys` and its
matching `stornvme.inf` in one of the supported versions:

| Version | Source media | `stornvme.sys` SHA-256 |
| --- | --- | --- |
| 10.0.26100.9539 | Windows 11 26100/26200.9539 | `10330d2cf54a03208c677713332c77e38ce5c0029d87cf7a0fd9af33e121d249` |
| 10.0.26100.9278 | Windows 11 26300.9457 ISO (`boot.wim` and `install.wim`) | `dd01b8ac34120dcc8ce451d7ff70cab4aeeddc9bdaaa55bc098d009891e583e6` |

`build.py` selects the version from the input hash and checks exact input and
output hashes. Those Microsoft inputs are not stored in this source repository.
