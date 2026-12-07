# ARM DRTM for Linux by NVIDIA

This page provides an overview of the first public Linux-side implementation of
[ARM DEN0113 ("DRTM Architecture for Arm")][den0113] in the context of
TrenchBoot and its applicability on ARM.  Even though the first implementation
is quite recent, it no longer looks like the only one.  See below for links to
the second set of patches (also from NVIDIA), but with a smaller scope as of
now.

See [DRTM on ARM][arm-drtm] for a more generic discussion on the topic and
[Qualcomm DRTM][qualcomm-drtm] for a look at an earlier proprietary
implementation of DRTM on ARM.

[den0113]: https://developer.arm.com/documentation/den0113/f
[arm-drtm]: ./DRTM_On_ARM.md
[qualcomm-drtm]: ./Qualcomm_DRTM.md

## The DRTM patches

The specific changes discussed here come from the [BMSAI-7.0 branch of
NV-Kernels][branch], which is NVIDIA's downstream Linux kernel.
As of 2026-09-30 (unchanged as of 2026-12-07), the branch consists of 88
commits in [this range of revisions][range].

BMSAI appears to stand for "Bare Metal Secure AI", a mode named in the release
notes of NVIDIA's [gpu-admin-tools][gpu-admin-tools].  The `SAUCE:` prefix in
commit subjects follows the Ubuntu kernel convention for patches carried out of
tree, i.e., not (yet) accepted upstream.

[gpu-admin-tools]: https://github.com/NVIDIA/gpu-admin-tools/releases

For completeness, and in case BMSAI changes are updated or stop
being available in this form, here is the `git log` of the patches (the hashes
could be used to recover the changes from GitHub most of the time):

<details><summary>`git log` of the commits (newest to oldest)</summary>

```gitlog
* 14816c792439 2026-09-23  NVIDIA: SAUCE: arm64: leave secure interrupts enabled during slaunch (BMSAI-7.0) <by Seth Forshee>
* 1018bf70bf8f 2026-09-21  NVIDIA: SAUCE: [Config] arm64: re-enable memory hotplug <by Seth Forshee>
* 2ac1c96c5bd6 2026-06-29  iommu/tegra241-cmdqv: Fix CMD_SYNC use-after-free on teardown <by Shameer Kolothum>
* 3d587f1e6310 2026-06-29  iommu/arm-smmu-v3: Manage teardown with devm <by Shameer Kolothum>
* ece855cfec3b 2026-09-17  NVIDIA: SAUCE: iommu/arm-smmu-v3: translate AST1150 devices under DMA isolation <by Raghupathy Krishnamurthy>
* 2b959af2642f 2026-09-17  NVIDIA: SAUCE: arm64: drtm: follow kernel ACPI table selection when measuring <by Seth Forshee>
* e908b6bcbceb 2026-09-17  NVIDIA: SAUCE: arm64: drtm: require an ACPI 2.0 RSDP <by Seth Forshee>
* 105090234342 2026-09-17  NVIDIA: SAUCE: arm64: drtm: use ACPI table definitions <by Seth Forshee>
* 66d659bdb069 2026-09-17  NVIDIA: SAUCE: arm64: drtm: require ACPI support <by Seth Forshee>
* 7076a27ca1f3 2026-09-17  NVIDIA: SAUCE: ACPI: move FADT address selection policy to a helper <by Seth Forshee>
* ca5073fff05c 2026-09-15  NVIDIA: SAUCE: arm64: drtm: validate address map bounds <by Seth Forshee>
* d7d0b9662759 2026-09-15  NVIDIA: SAUCE: arm64: drtm: disable the AML Load opcode <by Seth Forshee>
* 4aa56458a42f 2026-09-15  NVIDIA: SAUCE: ACPI: support disabling the AML Load opcode <by Seth Forshee>
* e260293b9ebb 2026-09-15  NVIDIA: SAUCE: arm64: drtm: validate translated EFI config table <by Seth Forshee>
* ec78021f6ec7 2026-09-15  NVIDIA: SAUCE: efi: factor out memory map address translation <by Seth Forshee>
* 3aa1c14bcd87 2026-09-14  NVIDIA: SAUCE: arm64: drtm: size event log for measured events <by Seth Forshee>
* b47c345ece5a 2026-09-11  NVIDIA: SAUCE: arm64: drtm: validate SMBIOS structure tables <by Seth Forshee>
* bdd991e927ea 2026-09-11  NVIDIA: SAUCE: firmware: dmi: add helpers SMBIOS entry point decoding <by Seth Forshee>
* d216e55c8b0e 2026-09-11  NVIDIA: SAUCE: arm64: drtm: reject Xen EFI parameters <by Seth Forshee>
* 6e2efe24fb8c 2026-09-11  NVIDIA: SAUCE: arm64: drtm: improve EFI FDT parameter validation <by Seth Forshee>
* bf51f77f11bd 2026-09-09  NVIDIA: SAUCE: arm64: drtm: wait for initramfs before unprotecting memory <by Seth Forshee>
* dadce2322eb2 2026-09-09  NVIDIA: SAUCE: arm64: drtm: require DMA isolation <by Seth Forshee>
* 921d8b5809c7 2026-09-09  NVIDIA: SAUCE: iommu/arm-smmu-v3: keep RMR streams blocked under DMA isolation <by Seth Forshee>
* 127567190fe3 2026-09-09  NVIDIA: SAUCE: iommu: support validation of strict DMA isolation <by Seth Forshee>
* 71aac8407949 2026-09-09  NVIDIA: SAUCE: iommu: support strict DMA isolation for DRTM <by Seth Forshee>
* 57fdbad7f064 2026-09-08  NVIDIA: SAUCE: arm64: drtm: validate EFI RNG seed table <by Seth Forshee>
* 26b0a4bd3a4b 2026-09-09  NVIDIA: SAUCE: efi: add a constant for the maximum random seed size <by Seth Forshee>
* d127287f7fd7 2026-09-02  NVIDIA: SAUCE: nvidia-firme: remove BMDR submission interface <by Raghupathy Krishnamurthy>
* 05b319c77615 2026-09-02  NVIDIA: SAUCE: arm64: use NVIDIA SiP IDs for Grace FIRME <by Raghupathy Krishnamurthy>
* 1717c2fbc8ef 2026-09-01  NVIDIA: SAUCE: arm64: drtm: attest KASLR seed provenance <by Seth Forshee>
* 635622073b90 2026-09-01  NVIDIA: SAUCE: arm64: drtm: prefer a trusted KASLR seed <by Seth Forshee>
* b689852d0332 2026-08-31  NVIDIA: SAUCE: nvidia-firme: expose extension inputs as write-only <by Raghupathy Krishnamurthy>
* a424dc1b15a9 2026-08-30  NVIDIA: SAUCE: arm64: drtm: validate initrd as a byte extent <by Raghupathy Krishnamurthy>
* 0516479a8fe6 2026-08-30  NVIDIA: SAUCE: arm64: drtm: measure the loaded image from _stext <by Raghupathy Krishnamurthy>
* a2c3de49f5a4 2026-08-30  NVIDIA: SAUCE: arm64: drtm: extend DLME measurements through FIRME <by Raghupathy Krishnamurthy>
* 262eae540295 2026-08-27  NVIDIA: SAUCE: arm64: drtm: add configurable failure policy <by Seth Forshee>
* ae9e72e714cd 2026-08-27  NVIDIA: SAUCE: arm64: drtm: use little-endian for kexec <by Seth Forshee>
* 82ad39ed9a00 2026-08-27  NVIDIA: SAUCE: arm64: drtm: reserve DTB handoff slot for kexec <by Seth Forshee>
* d2687951be6c 2026-08-27  NVIDIA: SAUCE: arm64: drtm: reject unsupported Normal-world DCE <by Seth Forshee>
* e103c523a370 2026-08-04  NVIDIA: SAUCE: arm64: relocate_kernel: invoke DRTM SMC handoff in relocate_new_kernel <by Dan Holmes-Mitra>
* 8c4716ef78c3 2026-08-04  NVIDIA: SAUCE: arm64: kexec_file: add DRTM Secure Launch discovery and SMC prep <by Dan Holmes-Mitra>
* 572cc0204964 2026-08-04  NVIDIA: SAUCE: arm64: drtm: advertise DRTM capability and sl_entry offset <by Dan Holmes-Mitra>
* 6d958836bbc6 2026-08-04  NVIDIA: SAUCE: irqchip/gic-v3-its: implement syscore shutdown callback <by Dan Holmes-Mitra>
* a3fcf4426171 2026-08-25  NVIDIA: SAUCE: arm64: drtm: canonicalize the final DLME image before remapping <by Raghupathy Krishnamurthy>
* 4efc22c5d1fa 2026-08-25  NVIDIA: SAUCE: arm64: drtm: don't pass EFI framebuffer information to the DLME <by Seth Forshee>
* 9fe869c70214 2026-07-27  NVIDIA: SAUCE: nvidia-firme: demote debugging messages to pr_debug() <by Seth Forshee>
* 2faf37151e1a 2026-07-27  NVIDIA: SAUCE: nvidia-firme: use offset correctly with FIRME_ATTEST_PAT_GET <by Seth Forshee>
* ebf999f2a9fd 2026-07-22  NVIDIA: SAUCE: arm64/efi: provide arch_ima_efi_boot_mode <by Seth Forshee>
* 486252c997ff 2026-06-23  NVIDIA: SAUCE: [Packaging] arm64: Install uncompressed Image for DRTM (tag: BMSAI-7.0-g486252c997ff) <by Ian May>
* 6a6d35f2dc9a 2026-07-20  NVIDIA: SAUCE: [Config] arm64: Disable MEMORY_HOTPLUG-dependent configs on arm64 <by Ian May>
* c4710087de24 2026-06-01  NVIDIA: SAUCE: [Config] arm64: Update annotations for DRTM <by Ian May>
* 14f0d6866bb9 2026-06-07  NVIDIA: SAUCE: arm64: Add NVIDIA FIRME attestation driver for DRTM baremetal attestation <by Mohamed Sunfeer>
* f032cd2b0067 2026-07-15  NVIDIA: SAUCE: arm64: drtm: seed kernel-image KASLR from a trusted RNG <by Raghupathy Krishnamurthy>
* c7159bd246a6 2026-07-15  NVIDIA: SAUCE: arm64: drtm: randomize the linear map from a trusted RNG <by Raghupathy Krishnamurthy>
* 00899074ad61 2026-07-13  NVIDIA: SAUCE: arm64: drtm: relocate whenever the reservation exceeds the image <by Raghupathy Krishnamurthy>
* 85d74abe56ae 2026-07-13  NVIDIA: SAUCE: arm64: drtm: probe DRTM_FEATURES only when a launch is requested <by Raghupathy Krishnamurthy>
* b8d4d77489ef 2026-07-12  NVIDIA: SAUCE: arm64: drtm: reclaim the EFI stub's writable statics after init <by Raghupathy Krishnamurthy>
* 0cda1c34a86c 2026-07-12  NVIDIA: SAUCE: arm64: drtm: report the DRTM launch decision before ExitBootServices <by Raghupathy Krishnamurthy>
* 7cc0526596d0 2026-07-12  NVIDIA: SAUCE: arm64: drtm: remove unused slaunch_exit() <by Raghupathy Krishnamurthy>
* d6341c9643e9 2026-07-12  NVIDIA: SAUCE: arm64: drtm: rename remaining lockdown references to DMA protection <by Raghupathy Krishnamurthy>
* d4edcf41f494 2026-07-12  NVIDIA: SAUCE: arm64: drtm: force EFI runtime services off on a DRTM launch <by Raghupathy Krishnamurthy>
* 175bf0566711 2026-07-11  NVIDIA: SAUCE: arm64: drtm: annotate endianness, drop unused drtm_parameters <by Raghupathy Krishnamurthy>
* 9a0a15bdda99 2026-07-11  NVIDIA: SAUCE: arm64: drtm: reserve a dedicated slot for the DTB-PA handoff <by Raghupathy Krishnamurthy>
* aabd3d6e1bd2 2026-07-11  NVIDIA: SAUCE: arm64: drtm: address review feedback (naming, logging, style) <by Raghupathy Krishnamurthy>
* f5ccc1a58a69 2026-07-10  NVIDIA: SAUCE: arm64: drtm: require ACPI mode after a Secure Launch <by Raghupathy Krishnamurthy>
* 1baf8260e0a3 2026-07-09  NVIDIA: SAUCE: arm64: drtm: fail closed if the DLME data header cannot be mapped <by Raghupathy Krishnamurthy>
* f0d7014b51b5 2026-07-01  NVIDIA: SAUCE: arm64: drtm: request Secure-interrupt disable across the launch <by Raghupathy Krishnamurthy>
* 0c399ab16817 2026-06-16  NVIDIA: SAUCE: arm64: drtm: add overlap fault-injection self-test <by Raghupathy Krishnamurthy>
* 766942067b49 2026-06-16  NVIDIA: SAUCE: arm64: drtm: refuse ACPI device-map of protected RAM <by Raghupathy Krishnamurthy>
* d55af809d474 2026-06-13  NVIDIA: SAUCE: arm64: drtm: Kernel-side event log buffer redesign <by Raghupathy Krishnamurthy>
* 347307bfea70 2026-06-13  NVIDIA: SAUCE: arm64: drtm: Add SHA-384 support for production DCE firmware <by Raghupathy Krishnamurthy>
* cb885cf3dd64 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Validate untrusted inputs before kernel boot consumes them <by Raghupathy Krishnamurthy>
* a13b53490490 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Validate (not measure) UEFI SRTM TPM event log <by Raghupathy Krishnamurthy>
* 37b610ed2199 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Measure kernel command line into DRTM event log <by Raghupathy Krishnamurthy>
* ff1cfe835a50 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Scrub PE/COFF ImageBase field pre-DRTM launch <by Raghupathy Krishnamurthy>
* 479155d3aeb9 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Move EFI-stub writable statics past _edata <by Raghupathy Krishnamurthy>
* 80577944465c 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Allow SECURE_LAUNCH with EFI_ZBOOT <by Raghupathy Krishnamurthy>
* c9de96a373e3 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Enable SECURE_LAUNCH by default and fix zboot link <by Raghupathy Krishnamurthy>
* 5617cafbdfc3 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Add CONFIG_ARM64_SECURE_LAUNCH Kconfig option <by Raghupathy Krishnamurthy>
* fc295600c1e4 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Self-test, fault-injection harness, slaunch_exit <by Raghupathy Krishnamurthy>
* db01132af3b1 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Initrd measurement <by Raghupathy Krishnamurthy>
* a3882c070c9c 2026-06-12  NVIDIA: SAUCE: arm64: drtm: DRTM event log extension (DLME-side TCG_PCR_EVENT2) <by Raghupathy Krishnamurthy>
* ca53494e5682 2026-06-12  NVIDIA: SAUCE: arm64: drtm: ACPI table measurement and hash-algo verification <by Raghupathy Krishnamurthy>
* f19064eb226c 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Raw EFI table validation (System Table, mmap) <by Raghupathy Krishnamurthy>
* 1f3570c0497b 2026-06-12  NVIDIA: SAUCE: arm64: drtm: slaunch_setup, EFI runtime disable, full-lockdown assertion <by Raghupathy Krishnamurthy>
* 6dc25fc15462 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Address-map validation and DTB validation (early init) <by Raghupathy Krishnamurthy>
* 07a4df620131 2026-06-12  NVIDIA: SAUCE: efi/libstub: arm64: Trigger DRTM Secure Launch from EFI stub <by Raghupathy Krishnamurthy>
* 7a4e9223d228 2026-06-12  NVIDIA: SAUCE: arm64: drtm: Add DRTM definitions and DLME entry stub <by Raghupathy Krishnamurthy>
```

</details>

And here is the set of files modified by those commits to give an idea of the
scope of changes:

<details><summary>`git diff --stat` of the commits</summary>

```gitstat
Documentation/admin-guide/kernel-parameters.txt |    8 +
Documentation/arch/arm64/booting.rst            |   11 +-
arch/arm64/Kconfig                              |  108 +++++++++
arch/arm64/configs/defconfig                    |    6 +
arch/arm64/include/asm/drtm.h                   |  180 +++++++++++++++
arch/arm64/include/asm/efi.h                    |    4 +
arch/arm64/include/asm/image.h                  |    3 +
arch/arm64/include/asm/kernel-pgtable.h         |    8 +-
arch/arm64/include/asm/kexec.h                  |    5 +
arch/arm64/include/asm/sections.h               |    1 +
arch/arm64/kernel/Makefile                      |    2 +
arch/arm64/kernel/acpi.c                        |   20 ++
arch/arm64/kernel/asm-offsets.c                 |    5 +
arch/arm64/kernel/efi-header.S                  |    7 +-
arch/arm64/kernel/efi.c                         |    6 +
arch/arm64/kernel/head.S                        |    2 +-
arch/arm64/kernel/image-vars.h                  |   20 ++
arch/arm64/kernel/image.h                       |   18 +-
arch/arm64/kernel/kexec_image.c                 |  114 ++++++++-
arch/arm64/kernel/machine_kexec.c               |   50 ++++
arch/arm64/kernel/pi/kaslr_early.c              |  112 ++++++++-
arch/arm64/kernel/pi/map_kernel.c               |   19 +-
arch/arm64/kernel/relocate_kernel.S             |   30 +++
arch/arm64/kernel/setup.c                       |   21 ++
arch/arm64/kernel/sl_stub.S                     |   56 +++++
arch/arm64/kernel/slaunch.c                     | 2497 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
arch/arm64/kernel/slaunch_firme.c               |   46 ++++
arch/arm64/kernel/vmlinux.lds.S                 |   51 ++++-
arch/arm64/mm/init.c                            |   54 +++++
debian.nvidia/config/annotations                |   18 ++
debian.nvidia/rules.d/arm64.mk                  |    4 +-
drivers/acpi/acpica/exconfig.c                  |    5 +
drivers/acpi/acpica/tbfadt.c                    |   20 +-
drivers/acpi/acpica/tbutils.c                   |   11 +-
drivers/acpi/tables.c                           |    5 +
drivers/firmware/dmi_scan.c                     |   62 +++--
drivers/firmware/efi/efi-init.c                 |   41 ++--
drivers/firmware/efi/efi.c                      |    7 +-
drivers/firmware/efi/libstub/Makefile           |    3 +-
drivers/firmware/efi/libstub/arm64-slaunch.c    |  278 ++++++++++++++++++++++
drivers/firmware/efi/libstub/arm64-stub.c       |   45 +++-
drivers/firmware/efi/libstub/efi-stub-entry.c   |   14 ++
drivers/firmware/efi/libstub/efistub.h          |   10 +
drivers/firmware/efi/libstub/fdt.c              |   26 +++
drivers/firmware/efi/libstub/kaslr.c            |    9 +-
drivers/firmware/efi/libstub/zboot.lds          |   10 +
drivers/firmware/efi/memmap.c                   |   24 ++
drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c     |   72 ++++--
drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h     |    1 +
drivers/iommu/arm/arm-smmu-v3/tegra241-cmdqv.c  |   15 +-
drivers/iommu/dma-iommu.c                       |    3 +
drivers/iommu/iommu.c                           |  103 ++++++++-
drivers/irqchip/irq-gic-v3-its.c                |    6 +
drivers/virt/coco/Kconfig                       |    2 +
drivers/virt/coco/Makefile                      |    1 +
drivers/virt/coco/nvidia-firme/Kconfig          |   16 ++
drivers/virt/coco/nvidia-firme/Makefile         |    2 +
drivers/virt/coco/nvidia-firme/nvidia-firme.c   |  361 +++++++++++++++++++++++++++++
include/acpi/acpixf.h                           |   11 +
include/linux/acpi.h                            |    2 +
include/linux/dmi.h                             |   20 ++
include/linux/efi.h                             |    6 +
include/linux/iommu.h                           |   17 ++
63 files changed, 4571 insertions(+), 123 deletions(-)
```

</details>

---

NVIDIA also has a second, independent set of Arm DRTM patches by Jason
Gunthorpe, posted upstream ([LWN][lwn], [v2][v2], [GitHub][gh]).  This page was
originally written against v2; [v3][v3] was posted afterwards, on 2026-11-20.
The rest of this paragraph reflects v3.  It supports compressed EFI images and
is marked experimental.  Its cover letter argues that Arm DRTM should launch
directly from the EFI stub rather than through GRUB, as TrenchBoot does on x86.
As of 2026-12-07, it covers less than BMSAI (no command-line, ACPI or initrd
measurement yet).

[branch]: https://github.com/NVIDIA/NV-Kernels/commits/BMSAI-7.0/
[range]: https://github.com/NVIDIA/NV-Kernels/compare/837b23f044def834f8a960451844925862f6788e...14816c792439188879218fe3faaa80e7d26e0a64
[lwn]: https://lwn.net/Articles/1096800/
[v2]: https://www.mail-archive.com/linux-doc@vger.kernel.org/msg49395.html
[v3]: https://www.mail-archive.com/linux-integrity@vger.kernel.org/msg06924.html
[gh]: https://github.com/jgunthorpe/linux/commits/arm64_drtm

## DRTM operation

### How DRTM is started

The implementation is largely self-contained, with the DRTM sequence starting
and ending in the kernel.  The early patches implement the launch between the
EFI stub and the kernel of the same EFI image.  Later patches add the ability
to `kexec` into a DRTM-capable kernel, in which case one kernel launches
another.

The EFI stub approach doesn't need a bootloader, but it needs kernel parameters
to somehow include `drtm=on` (configured at build time or passed at run time),
which is a typical bootloader's duty.  The `kexec` approach is meant to fit
into Linux-based bootloaders, like [LinuxBoot][linux-boot] or [u-root][u-root]
(mentioned in commit `572cc0204964db645859b6f442627ebf9944e70c`).

In both cases, the kernel initiates DRTM and reaches the same dedicated entry
point.  One crucial step is reserving the space for DLME data (specified by
DEN0113) _after_ the kernel image in preparation for a dynamic launch.  The rest
is quite simple due to D-CRTM on ARM doing most of the work by itself.

The start of a dynamic launch is also the place where DMA protections are
requested and memory for a normal-world DCE is allocated.  This specific
implementation only ever requests complete DMA protection (i.e., all physical
memory) and fails if a normal-world DCE is detected.

[linux-boot]: https://www.linuxboot.org/
[u-root]: https://u-root.org/

### DRTM entry point

Works about the same as in TrenchBoot: do minimally necessary bookkeeping and
continue the boot process as normal.  Various DRTM-specific handling is spread
out along the boot process at appropriate places.

The only data passed from the DCE-preamble (EFI stub or `kexec` code) is an
8-byte DTB pointer, which actually gets an entire memory page to avoid clashing
with the kernel data in any way.

### DRTM handling

Most of the processing happens here:

1. Parsing of DLME data passed in by D-CRTM.
2. Validation of all inputs (command-line, EFI, ACPI, DTB, etc.) against the
   memory map.
3. Hardening configuration (e.g., releasing protections later in the boot).
4. Taking measurements of untrusted inputs.
5. Waiting until proper memory protections are established and removing those
   imposed by D-CRTM.

There is too much in here to cover in much detail, but some of these topics are
covered in the sections below.

### FIRME

ARM has the [DEN0149 specification][den0149] which includes a secure service
that can be used for remote attestation.  Judging by the commits, NVIDIA has a
service to this effect which gets utilized along with this DRTM.

In particular, it acts as an alternative to a TPM, with its own equivalent of
PCRs and a way to extend them.  While DEN0113 talks about extending PCRs,
none are extended by these patches.  Instead, as Linux takes measurements of the
data, it sends digests to FIRME.  Then it appends those measurements to an event
log in TCG2 format and publishes the log to user-space via `securityfs`.
That may work for taking a look at measurements, but won't allow reproducing
the state of PCRs, since the kernel's measurements never reach the TPM.

As of v2.16.0, upstream [TF-A][tf-a] provides no fTPM, its DRTM implementation
never extends TPM PCRs (it only records measurements in an event log passed to
the DLME), and CLOSE_LOCALITY is unsupported.  So with upstream TF-A, neither
firmware nor kernel measurements reach a TPM; whether NVIDIA's firmware differs
is unknown.

[den0149]: https://support.arm.com/documentation/den0149/latest/
[tf-a]: https://github.com/ARM-software/arm-trusted-firmware/

### Hardening

This is the more interesting part of the patches.  Quite a lot of care has been
taken to shield a kernel running under DRTM from the influence of devices
outside of its control.  This includes not just effects from something happening
in parallel, but also the processing of the untrusted data the kernel has to
handle as part of the boot process.

Here's an incomplete list:

- EFI runtime gets disabled.
- DTB, initrd, ACPI and EFI tables are validated and measured.
- A more secure source of randomness is picked.
- DMA configuration is forced into a more restrictive mode for the duration of
  the boot.
- ACPI's `Load` operator is disabled to not introduce new tables after the
  dynamic launch.

### What's missing from DEN0113

The largest missing bit is DLME measurements not reaching TPM.

Normal-world DCE is explicitly unsupported at this point.

Only a small subset of DRTM errors is declared (-1, -2, -3,
-5; no `NOT_FOUND`, which is -4).

Only complete DMA protection is supported by the DCE-preamble side.  The DLME
side, after verifying that there is only one range, carries on parsing the
ranges with no assumptions on their number, kind, or order.  DEN0113 requires
the ranges to be sorted, coalesced and non-intersecting; the DLME side does not
rely on that.

### Limitations

Not compatible with compressed UEFI image (`CONFIG_EFI_ZBOOT`).

The changes won't start DRTM when run in Xen.  It wouldn't work anyway, just
stating this explicitly.

Requires ACPI, which is implied by DEN0113, so more of a dependency.

A few smaller/optional things are likely missing, but most of what there is to
support in DLME per DEN0113 looks present.

## Comparison with TrenchBoot

The following table lists some design decisions, but mostly summarizes what's
been observed at this moment.  Keep in mind that things may change.

| Aspect               | BMSAI                     | TrenchBoot Linux
| ------               | -----                     | ----------------
| Measurement policy   | Fixed and discovered data | Configurable by DCE-preamble
| Measurement storage  | Memory, FIRME (1)         | Memory, TPM
| securityfs           | slaunch/drtm_event_log    | slaunch/eventlog, slaunch/txt/*
| EFI services         | Disabled                  | Available (while they are disabled in Xen)
| Validates DTB        | Yes                       | Not applicable on x86
| Validates ACPI       | Yes                       | No, only a copy of DMAR comes from TXT
| Validates initrd     | Yes                       | Yes
| Validates EFI tables | Yes                       | Yes
| AML Load opcode      | Disabled                  | Enabled
| Safe RNG seed        | Yes                       | `RDRAND` with other sources may be good enough on x86
| DMA constraints      | Enforced                  | Recommended to enable during build
| Have builtin tests   | Yes, of two kinds         | No, but some external tests exist

Footnotes:

1. This is optional (configured at build time).  Additionally, the kernel only
   sends FIRME the measurements it took itself.  Without
   `CONFIG_ARM64_SECURE_LAUNCH_FIRME`, the kernel's measurements exist only in
   the event log.

## References

- <https://bugs.launchpad.net/ubuntu/+source/linux-nvidia/+bug/2161563>
    + pre-builds of BMSAI downstream Linux
    + mentions Grace/GB200/GB300
    + points at TF-A as trusted firmware
    + references [Secure Launch - DRTM solution on Arm platforms][lpc2024],
      which covers a different Arm DRTM approach
- <https://github.com/NVIDIA/NV-Kernels/pull/497>
    + looks like some review of the changes was/is happening here
- <https://github.com/NVIDIA/edk2-nvidia/tree/main/Silicon/NVIDIA/Server/TH500>
    + EDK2 components for TH500
    + TH500 and Grace GB300 are mentioned in some commit messages and appear in
      the changes

[lpc2024]: https://lpc.events/event/18/contributions/1814

### Discussion and presentation at LPC 2026

Piotr Król's [talk on DRTM on Arm][lpc2026] ([presentation][lpc2026-yt],
[discussion][lpc2026-yt-dis]) mentions both patch sets from above.  Jason
Gunthorpe, the author of the one sent upstream, is participating in the
discussion after the presentation.

Paraphrasing replies on the subject of what lands first:

- An audience member ([1](https://youtu.be/OPRciCSsdS4?t=31550),
  [2](https://youtu.be/OPRciCSsdS4?t=31648)): TPM refactor patches have to
  land first, because it's a blocker for the rest of x86.
- Jason Gunthorpe ([1](https://youtu.be/OPRciCSsdS4?t=31627),
  [2](https://youtu.be/OPRciCSsdS4?t=31807),
  [3](https://youtu.be/OPRciCSsdS4?t=31986)): TPM isn't used in current ARM
  patches.  First add architectural bootloader code for DRTM, add attestation
  subsystem, then TPM can be plugged in in parallel with hardening.

Other topics:

- TPM locality and using DRTM PCRs for sealing.
  [1](https://youtu.be/OPRciCSsdS4?t=31652)
- ARM Specification.  It is good for Linux, but could be improved.
  [1](https://youtu.be/OPRciCSsdS4?t=31851)
- GRUB and DRTM launch process. [1](https://youtu.be/OPRciCSsdS4?t=31999)
- Demand for DRTM, DRTM vs. SRTM, tboot in Linux.
  [1](https://youtu.be/OPRciCSsdS4?t=32206)
- Dependencies on hardware vendor and its blobs.
  [1](https://youtu.be/OPRciCSsdS4?t=32297)

[lpc2026]: https://lpc.events/event/20/contributions/2577/
[lpc2026-yt]: https://youtu.be/OPRciCSsdS4?t=30955
[lpc2026-yt-dis]: https://youtu.be/OPRciCSsdS4?t=31550
