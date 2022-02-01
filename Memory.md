# Chapter 6 Memory

## Memory Overview

Memory stores information and software so that computer systems can operate. There are two main types of memory. Random Access Memory (RAM) and Read Only Memory (ROM). Each has their own pros and cons. For example,  RAM is faster than ROM, but the data that it holds is lost when it loses power. Whereas ROM, although slower, continues to keep data stored without power.

There are two different types of RAM. They are Dynamic RAM (DRAM) and static RAM (SRAM). Most memory located on motherboards is DRAM. SRAM is what’s known as cache memory, which we learned about in last week’s reading. It holds the most frequently used data for the CPU so that it doesn’t have to look for it in the DRAM or Hard Drive. Therefore it is the fastest memory type. The data stored on the DRAM chips leaks out over time, this means that it needs to be rewritten periodically. This is what’s known as the refresh process and is part of the reason that DRAM is slower than SRAM.
	
In terms of speed, memory is ranked in this order: SRAM or Cache memory -> DRAM -> Hard Drive. 
	


## Planning a Memory Installation (Memory Module Types and Memory Features)

The type of memory you put in your system is highly dependent on the chipset of your motherboard. The chipset determines what memory and other hardware is compatible with your system. There are several different types of memory modules. In the text they range from DDR-DDR4, although now there is DDR5 RAM available. Each stick of RAM is the same physical size, but are different in the number of pins they have and their clock speed/data transfer rate. DDR4 is faster than DDR3, DDR3 is faster than DDR2, and so on. 
	
Memory also comes with features that may or may not be supported by the motherboard. These features range from methods to checking data accuracy to how it banks data. There’s a lot that goes into compatibility between the motherboard and the memory. For example, if you were to go buy some DDR5 RAM right now, most motherboards would be incompatible with it. Fortunately, it’s pretty easy to find the documentation on what will work and what won’t. Usually there is a compatibility list attached to whatever hardware you’re looking at. From RAM to CPU/GPU compatibility, the information is usually pretty easy to find. There are even sites like pcpartpicker that have built in compatibility checks that warn you if parts you are trying to mix have compatibility issues. 


## Windows Disc Caching ???

Disc caching uses what’s called virtual memory. It’s when a dynamic portion of hard drive space is used as if it were RAM. This means that the amount of hard drive space being used as RAM is constantly changing depending on the needs of the Operating System. The block of space on the hard drive that is used is called a swap file. This can also be called a page file or paging file.	

Some of the more technical language in the description of how virtual memory functions in 32 bit vs 64 bit windows is a bit confusing. I have trouble following along when it talks about the limitations, etc.

 
## Monitoring Memory Usage in Windows

You are able to monitor memory usage with Windows in real-time within the performance tab inside of task manager. You can easily see the amount of memory in use, cached, available, and more. You can also see the speed of your RAM in MHz. These could be helpful in determining and diagnosing performance issues you might be having on your system. It will be easy to tell if your system is being bottlenecked or has reached its limits by checking your memory performance to see if your usage is maxed out.


## Flash Memory

Flash memory is a type of solid state memory that holds data regardless of whether it is powered or not. (Unlike SRAM which only holds data when it’s powered). Also, unlike DRAM, there is no refresh process. Any device that can continue to store data without power, like a cell phone, tablet, camera, etc. uses flash memory. Nowadays you are able to store an immense amount of data in a flash memory device the size of your thumb. From what I’ve learned so far I think that it’s the greatest storage solution we have. It’s small, inexpensive, and used everywhere.



## Guiding Questions

**Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?**

I’ve only ever run into this issue once. There was a game that I played and some people were experiencing a memory leak problem. How I understood it was basically the game would allocate or demand a certain amount of memory and then even though it didn’t need it anymore or was done using it, would forget to delete whatever it was. This would compound until everything crashed because it was taking up all my RAM. Eventually the problem was fixed and I could play the game again, but I didn’t realize what the issue was until I did some googling and saw what was happening in my task manager. 
Outside of that scenario the only other time I’ve run into issues with memory was in VM’s last semester. There were some problems running certain labs because we weren’t allocated enough RAM for the VM so things would take a long time or crash.

**Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision?**

I think flash memory is definitely better than the sort of outdated traditional HDD. It’s smaller, less prone to damage if treated properly, faster, and generally less expensive. I think most systems now use SSDs. My PC has a M.2 SSD which has my operating system on it and a couple other SSDs for storage. SSDs use mostly flash memory from what I’ve read, so we are moving farther away from the spinning disc and more to types of flash memory.
