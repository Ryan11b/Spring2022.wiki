## Drive Partitions
In this lab we learned about drive partitions and looked at our own drives with the Disk Management program as well as Windows tools in the CMD prompt.

## CMD Line


* ```diskpart``` : A windows tool for observing disks
* ```list disk``` : Lists the physical disks on the computer
* ```list volume``` : Lists logical volumes of the disc and other info. (Drive letter, Drive labe, File System, Type, Size, Status, etc).
* * ```select disk``` : Selects a disk EX: ```select disk 0```
* * ```detail disk``` : Provides you with further information about the selected disk 
* * ```uniqueid disc``` Provides you with the GUID of the disk

* ```chkdsk```: A windows tool that checks disks for errors or issues with the file systems and provides options for possible repair