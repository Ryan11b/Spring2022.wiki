## Drive Partitions
In this lab we learned about drive partitions and looked at our own drives with the Disk Management program as well as Windows tools in the CMD prompt.

## CMD Line


* ```diskpart``` : A windows tool for observing disks
* ```list disk``` : Lists the physical disks on the computer
![listdisk](https://user-images.githubusercontent.com/78172218/155028515-5889c2c4-085f-48c0-b8cc-0c6f1b85af65.JPG)

* ```list volume``` : Lists logical volumes of the disc and other info. (Drive letter, Drive labe, File System, Type, Size, Status, etc).
![listvoluime](https://user-images.githubusercontent.com/78172218/155028520-9220d32d-0705-4de0-be42-733425503656.JPG)

* * ```select disk``` : Selects a disk EX: ```select disk 0```
* * ```detail disk``` : Provides you with further information about the selected disk 

![selectdetail](https://user-images.githubusercontent.com/78172218/155028523-64c61124-566e-4cc9-935a-ad672b7e1ae0.JPG)

* * ```uniqueid disk``` Provides you with the GUID of the disk

![id](https://user-images.githubusercontent.com/78172218/155028665-ece2718f-ff89-49f0-91d1-13ca5c1358ff.JPG)


* ```chkdsk```: A windows tool that checks disks for errors or issues with the file systems and provides options for possible repair