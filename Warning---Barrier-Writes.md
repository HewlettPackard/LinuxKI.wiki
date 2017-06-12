## LinuxKI Warning
 
### Performance impact of barrier writes on Oracle DB writers using Oracle ASM
Date: 02/27/2013
updated: 11/06/2014

### Problem

When using Oracle Automatic Storage Management (ASM), Oracle accesses the block devices directly, instead of using a file system.    When Oracle opens the block devices, it sets the O_SYNC flag to ensure that writes are synchronous.   The O_SYNC flag can then potentially cause Linux to issue barrier writes to the block device for each physical write request sent to the device.   The barrier writes can cause the Oracle DB writers to be delayed in the io_submit() system call and can result in "Free buffer busy" wait in Oracle.   Barrier writes can also impact the Oracle Redo Logwriter as well. 

One of the purposes of this article is to show how the LinuxKI Toolset can be used to troubleshoot performance issues on Linux systems.

### Background

The purpose of barrier writes it to ensure the on-disk consistency and ordering of critical data.    The barrier writes are implemented using the SYNCHRONIZE_CACHE SCSI command.    The  SYNCHRONIZE_CACHE command forces the disk to flush its internal disk cache to the physical spindles, so that a power outage does not cause any loss of data.   However, with more intelligent disk arrays, with battery-backed (non-volatile) cache, barrier writes are typically not needed.     

Whether or not the SYNCHRONIZE_CACHE command is issued depends on how the storage array advertises itself.   If the array advertises as "write cache disabled" or "write through cache", the SYNCHRONIZE_CACHE command is not issued.   Note that some disk arrays with non-volatile caches will advertise as "write cache disabled" even though it does indeed have a write cache.     However, if the array advertises as "write cache enabled" or "writeback cache", the SYNCHRONIZE_CACHE command would be sent for synchronous writes to the device.   The write cache behavior can typically be seen during bootup, for example:

    sd 7:0:5:0: [sdo] Write cache: enabled, read cache: enabled, supports DPO and FUA

The LinuxKI Toolset can show the barrier write and the potential impact it can have on performance.   In the LinuxKI trace data, a barrier write sequence looks similar to the following...

    0.018948 cpu=1 pid=9999 block_rq_insert dev_t=0x04100030 wr=write flags=SYNC|**FLUSH sector=0x0 len=0**
    0.018949 cpu=1 pid=9999 block_rq_issue dev_t=0x04100030 wr=write flags=SYNC|**FLUSH sector=0xffffffffffffffff len=0**
    0.019129 cpu=18 pid=13147 block_rq_complete dev_t=0x04100030 wr=write flags=SYNC **sector=0x0 len=0** qpid=0 spid=0 qtm= 0.000000 svtm= 0.000000

Note that the block_rq_insert and block_rq_issue records will have the FLUSH flag set.   The sector will be either 0x0 or 0xffffffffffffffff, and the length will be 0.    For the block_rq_complete will be similar, but the FLUSH flag may be cleared.   Also note that the service time (svtm) will show 0.000000.   Unfortunately, kiinfo cannot track the queue time (qtm) and service time (svtm) since a valid sector and length are not used.  But note the different time difference between the block_rq_issue and block_rq_insert is the actual service time (0.019129 - 0x018949 = 0.000180 seconds).   Note the barrier write is fast, but it is overhead and it is synchronous.  
 