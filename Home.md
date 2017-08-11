# Adaptec SAS RAID 3805 with Firmware/BIOS 5.2.0 Build 17342

:warning: Prior to BIOS build 17342, the card cannot use disks larger than 2TB (see [release-note](https://storage.microsemi.com/en-us/support/raid/sas_raid/sas-3805/release_notes/relnotes_arc_fw-b17342_asm-18579_pdf.htm?nc=/en-us/support/raid/sas_raid/sas-3805/release_notes/relnotes_arc_fw-b17342_asm-18579_pdf.htm)).

Tested with 4TB disk:

```
   Mediasize: 4000787030016 (3.6T)
```

Disk is exposed by the ASR-3805 as:

```
aacd0: 3814400MB (7811891200 sectors)
```

That's 3999688294400 bytes, so 1098735616 are invisible at end of disk.  The first 1071297536 bytes are unused, and the ASR metadata is located in the last 27438080 bytes.