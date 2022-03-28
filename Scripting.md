### Scripting Overview

A script is essentially a series of instructions or CMDs that are executed to automate a task or tasks. 

I’ve already used all of these commands quite a bit, so I didn’t go into significant detail on how to use them or what they did. The more detailed version of the journal is in my github, where I have some examples of the CMD syntax.


### Command Prompt Overview

The command prompt is a frequently used application within Windows. It can be used when troubleshooting problems or just navigating through different tools available to the user. Although it is simple it is incredibly powerful and a valuable tool to understand.

### Command Prompt Basics

While using the command prompt it is important to track where you are when typing in commands, depending on the command it matters where you are inside of the directories/files. Files are organized in directories. The main directory that everything stems from is the root directory. Inside of the prompt it is the drive letter followed by a :\> (C:\>). The root directory branches into directories which then break into files. Directories are essentially folders. There is a master folder and then folders inside that folder and inside those folders are files. While inside of the CMD prompt your location is determined by the file path to the left of where you are typing.   

### Moving Around From A Command Prompt

The command ```cd``` or change directory is the most common way to traverse directories within the command prompt. Going to a specific directory requires you to type the exact path of the directory after the command. Once inside of a directory, moving down one directory requires no backslash. Moving backwards a directory uses two periods after the cd cmd.

### The MD and RD Commands

The ```md``` command makes a directory wherever you are within the prompt. The ```rd``` command removes a directory or subdirectory, as long as there are no files within the directory.

### Two Useful Commands: Del and Type

The ```del``` or delete command is used to remove a file, unlike the ```rd``` command it cannot remove a directory. The ```type``` command displays the contents of .txt or .bat files. Using the ```| more``` parameter with the type command allows you to more easily view the file, pressing the spacebar moves down the contents of the file one screen at a time.


### Copying Files

Depending on the situation there are several commands to use when copying files. The ```copy``` command simply copies a file. The ```xcopy``` command is used to copy and backup files or directories. The ```robocopy``` command allows you to fully copy a directory and all of its contents and attributes, including subdirectories and their contents. 

### The Attrib Command

The attrib command is used for setting, removing, or showing the attributes of a file or directory. Possible attrib commands are read-only, archive, system, and hidden. Read-only protects files from being changed or deleted. Archive marks files that have changed since their last backup. System designates a file as a system file, which hides it in directory listings. Hidden allows file and directory hiding. The attrib cmd uses the +x switch where:
* Read-only : ```r```
* Archive : ```-a```
* Hidden: ```h```
* System: ```s```
* Removing Attributes requires - before switch ( ```-r```, ```-h```, ```-s```)
EX: ```attrib +r +h test.txt``` (File is set to read only and hidden)

### Why Learn Commands?

It is important to know your way around a CMD prompt because often they are required to troubleshoot problems, or make finding problems easier. The commands that are used within the prompt can also be used within scripts to automate tasks that might be annoying to do manually. You could write a script that pings all of your endpoints and returns whether they are responding or not and run it in seconds, where manually it could take hours depending on the amount of machines you have. There are a lot of things that you could automate, knowing commands and what can be done with them can make your job significantly easier.

### Powershell

Windows PowerShell is essentially a more powerful cmd prompt. You can execute commands with it or write scripts which are essentially a series of commands used to automate the completion of a task or tasks and execute the script using powershell.

## CMD EXAMPLES
![1](https://user-images.githubusercontent.com/78172218/160492919-1ae94116-9c5c-49be-8942-9f8daf81dabd.JPG)
![2](https://user-images.githubusercontent.com/78172218/160492924-b8072865-a6b5-4b4d-bb55-ed51f2e2d49c.JPG)
![3](https://user-images.githubusercontent.com/78172218/160492928-2f95a127-0a76-4c50-bc6b-385d046a30c6.JPG)
