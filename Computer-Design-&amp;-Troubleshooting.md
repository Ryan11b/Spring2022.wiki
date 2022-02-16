# Chapter 12


There was a lot of information in this chapter. A lot of it I've had experience with before doing my own research when building PC's in the past. Understanding the basic functions of all the components, what they are used for, and compatible with seem to be the foundation of the chapter. You need it to design a proper system and to troubleshoot problems within a system. 


**Computer System Design**

When designing a computer it’s important to know what it’s going to be used for. The hardware that you choose in the system could vary drastically depending on its use. A system used for CAD/CAM would be built with different specs then one built for just normal business work, or one being used as a server. It’s important to know what each component of the PC does, so that you know what you will need to focus on depending on the task the system will be completing. This goes for things like the chipset as well, some have better use cases than others, so being cognizant of all these variables will help you in building something that is right for the job.

**Troubleshooting**

The main objective is to return the computer back in working order. There are a lot of different moving pieces within a system, so it can be difficult to figure out what exactly is causing the issue. Depending on what is going on, understanding how the system works and what each piece does can be a big help in determining why the system is failing. The reading mentions 6 steps that you should go through while in the process of troubleshooting and issue.


**These are the 6 steps to logical troubleshooting**:

1. **Identifying the problem**

* It can help to have the user demonstrate or re-create the problem they are describing, this can rule out user error)

2. **Establishing a theory of probable cause**

* To determine probable cause its important to have witnessed the actual issue, this way you have a better idea as to what is actually going on. Understanding the boot process and POST done by the BIOS can be a big help when diagnosing hardware issues. POST codes can provide a lot of information to help determine hardware malfunctions.
 
3. **Testing the theory to determine the cause**

* Once you have an idea of what the problem is it's time to test the theory, if the problem isn't what you anticipated, its time to reevaluate. 


4. **Establish a plan of action to resolve the problem and implement the solution**

* The plan should take you through resolving the problem, as well as implementing a solution. Make sure you understand the problem before making a plan, so you don't waste time while trying to resolve it.

5. **Verify full system functionality and if applicable implementing preventative measures**

* It's importand not to assume the problem is fixed, fixing one thing can lead to problems somewhere else. Verifying that the system functions as intended under its normal circumstances is necessary before assuming the problem or problems are completely resolved.

6. **Document findings, actions, outcomes**

* Well documented problems and fixes can help you down the road (like the tech journals), they could also be used in an invoice if billing is necessary.
 

**Basic Steps on Startup**

Knowing and understanding how the BIOS functions on startup can be helpful in diagnosing hardware related issues. BIOS/EUEFI control the boot process of the system. Depending on the system, the way that BIOS communicates may be different. It may communicate with messages, beeps, or both. Knowing the documentation of the BIOS chip manufacturer is important for understanding your BIOS codes. 

1. A power good signal is sent from the power supply.
2. The CPU looks in BIOS for software.
3. The CPU executes the POST (only audio errors available at this point).
4. The computer assigns system resources to ports, devices, and adapters.
5. The computer initializes video—a cursor appears.
6. POST continues checking hardware.
7. The computer looks for an operating system from the BIOS-specified boot order devices.
8. The computer loads the operating system or halts with an error.

 

