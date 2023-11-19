Should you want to remove all the hash file recursively, use this Linux command:

Go to directory in terminal

`cd /path/to/dir`


Then run:

`find ./ -name "*.aghash0" -type f -print0 -delete`