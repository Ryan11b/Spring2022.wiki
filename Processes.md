# Chapter 7- Processes

## Storage Device Overview

Data is usually stored on hard drives. Optical, flash, and magnetic media are all types of physical hard drives. “Cloud” storage, where a lot of people save things or back up their devices, is just a ton of hard drives/servers/etc in an offsite location somewhere hosted by whatever company is offering the storage.


## Hard Drive Overview

Hard drives come in different sizes and can be found inside devices as well as connected externally. Hard drives have larger capacities than flash drives and move data faster than tape drives. The storage limits of hard drives has increased dramatically over the years, now extending into terabytes. The two most common types of hard drives are magnetic and solid state.

## SSD Overview

SSD stands for Solid State Drive. Instead of using platters/motors/other mechanical parts SSDs use DRAM or flash memory to store data. SSDs are an upgrade over HDDs in almost every sense. They are faster because they utilize flash memory. they are less prone to failure, as they are simpler in design and have a lot less moving pieces. They are smaller, more quiet, long-lasting, are able to tolerate temperature extremes, and be jostled around without risk of damage.

SSD’s write data differently than mechanical hard drives. While writing they may have to erase and move data around before writing it to memory. The amount of data erased is based on the write amplification of the drive. Wear leveling is used to erase and write the data using all of the memory blocks available on the drive. This process is still faster than writing on a mechanical drive, but it does take longer to write to a SSD than it does to read from one. 

SSD’s use what’s known as the NAND structure. It is used to determine if data is stored in a location or if it’s empty. It indicates this using bits. 1 bit indicates no data while 0 bits indicate the presence of data. NAND flash memory retains data even when it has no power. 

SLCs are single level memory cells and they store 1 bit in each memory cell and last longer than their counterparts the MLCs. MLCs are multi level memory cells and store more than 1 bit in each cell but have slower speeds and are cheaper to produce.

## Hard Drive Interfaces Overview

The interface governs communication with the drive. The two major interface options for hard drives today are integrated drive electronics (IDE aka ATA or EIDE) or small computer systems interface (SCSI). IDE is common in computers while SCSI is common within network servers.
Both interfaces have moved from parallel architectures to serial architectures. A serial architecture is a point to point bus where there is a single connection to the controller. Bits are sent one at a time over a single link. This type of architecture is easier to configure and scales better than the previous one.	

In smaller devices like laptops some SATA interfaces are being replaced with M.2. This can also be found on some desktop motherboards. I have an M.2 drive on mine.

## Hard Drive Preparation Overview

**Cluster**

A cluster is the smallest amount of space reserved for a file and is made up of a number of sectors

**Sector**

Tracks are separated into sectors. Sectors usually store 512 bytes of data. The number of sectors in a track varies. Outer tracks hold more data than inner tracks, which means they contain more sectors.

**Cylinder**

A cylinder consists of all the tracks that it corresponds to and is the same track on all platters. EX: Cylinder 0 consists of all track 0’s, Cylinder 3 consists of all track 3’s.


## Fault Tolerance

Fault tolerance is the ability to continue functioning after hardware or software failure. A drive or RAID array could be used to enhance your systems fault tolerance. If a drive fails it could be rebuilt by the other drives. It’s just an extra layer of protection against catastrophic failures. 
