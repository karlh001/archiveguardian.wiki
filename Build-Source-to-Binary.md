# Build

To build the python script into a standalone binary follow these steps.

Download file

> /src/ag.py

cd to directory, e.g

> cd ~/Downlaods

Install these packages if not already installed

> sudo apt install python3-pip patchelf python3-pip

And add the python module

> python3 pip -m install nuitka3

Finally, complie:

> python3 -m nuitka3 --standalone --onefile ag.py -o ag.bin
