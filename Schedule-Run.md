# Run on Schedule

## Linux 

On Linux, use crontab.

> crontab -e

Add line:

> 0 1 * * * /usr/bin/ag -d ~/Pictures > ~/Documents/ag.log

The above example will run at 1am every day and output to log file ~/Documents/ag.log. Remember to point the task to executable (/usr/bin/ag). 

## Windows

Use Task Scheduler. [Click here](https://karlhunter.co.uk/Journal/2023/02/06.html) for instructions on how to create a schedule. Remember to add "-d /path" within the "add arguements" section. 