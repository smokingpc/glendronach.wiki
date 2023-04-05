Hi, This is SmokingPC(Roy Wang).

In my job, we've suffered that there is no open source NVMe driver for windows.

So I built project Glendronach.

My driver in Glendronach is "SpcNVMe".

# SpcNVMe is a OPEN SOURCE driver, Licensed by MIT license.
# Please keep my id and name as "original author" in source code if use this code.
# SpcNVMe is built according NVMe v1.0 and v1.3 spec.

This is a Storport Miniport driver, and doesn't support Win7 SP1 and older windows ver.

If I have time in future, I could try to re-implement it to SCSI Miniport to support older windows.


Any feedback is welcome. :)