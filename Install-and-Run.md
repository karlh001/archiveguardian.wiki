## Installation 

Download and unpack the archive. Copy 'ag' to your user bin for easy use on the command line. 

> sudo cp ag /usr/bin/ag

Alternatively, if you want to run directly from directory:

> ./ag

Open the terminal and type: 
 
> ag

If you see an output it works.

> ArchiveGuardian version 1.2
> Please choose a directory option. -d /path/to/files/

_If not_, make sure you are in the same directory. If you are unable to run ag on your system, and have python3 installed (most Linux OS do), try running [ag.py](https://github.com/karlh001/archiveguardian/wiki/ag.py-File) source file. You will need to interrupt using python first:

> python3 ag.py -d /path/to/files/ 

## Run 

To scan your first directory add the -d flag followed by your path.  

> ag -d /home/Pictures/ 

Type 'y' to confirm the input directory 

> Do you want to run on directory? /home/Pictures/ (y or n): 