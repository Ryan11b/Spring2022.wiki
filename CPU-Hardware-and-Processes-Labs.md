# CPU Hardware Lab

In this lab we took a closer look at Motherboard and CPU specs, as well as CPU utilization. We looked at our own processor's specs, compared processors used for different things, and dove into a technical manual for a CPU and motherboard. We also did our own research on a device and compared it to what we have seen so far.  

One thing that I found interesting was really comparing different CPUs and seeing what the manufacturers focused on depending on the intended use for the CPU. Looking at the Xeon and Atom processors and seeing the clock speeds were similar, but the number of cores and threads on the Xeon processor were way higher than that of the atom CPU. So despite the clock rates being similar, the Xeon could process an insane amount of data at once compared to the Atom CPU. Which makes sense, because thats what it was designed for, and the Atom CPU is for smaller electronics where there isn't a need to process data of that magnitude. But just having that understanding of how the CPU works and being able to pick up on stuff like that by just seeing the specs is cool.

# Exploring Processes Lab

In this lab we used a program called process explorer to get a better look at processes and how applications are actually running and what they are doing behind the scenes. With the program we could see the parent process, like google chrome, and then all the processes that were associated with it. 

![parent](https://user-images.githubusercontent.com/78172218/153611164-5b224c13-ac98-4920-bcb9-c1b0a3499666.JPG)


We also could see things like the process ID (PID). I've been exposed to this in other systems courses, I remember using powershell to kill a process using its PID. I had never looked at threads before though so that was all new to me. Each process has threads that are associated with it and are used as space by the CPU to help execute the process. A process can have one or more threads. With the program we were able to see the thread IDs or TIDs of a process. 

![tid](https://user-images.githubusercontent.com/78172218/153612363-4aab201d-da20-4d6f-bbc1-91cf621bcde0.JPG)


Each thread has whats called a stack, which is a block of memory where the thread manages its program contents.
