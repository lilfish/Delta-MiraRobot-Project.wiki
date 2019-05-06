# Structure of the Mira robot

For the Mira robot we decided on making a quite simple but strong folder structure:

![Structure image](https://i.imgur.com/8WlYZxf.png "Structure image")

*Figure 1. Folder Structure*

In Figure 1 above, you see we are using RaspbianLite. We decided on this because it´s an easy and fast to use operating system.

The structure is as follows:
* Root folder of Raspberry Pi:
  * ``main.py``:   This python script is the heart of the code 
  *  modules: Folder for all the modules we made. For example: facial recognition, etc. If a module has multiple files it will have its own folder.
  * libraries: Libraries needed to control hardware
  * data: Folder used to save .txt or .csv files to read for the python programs.
    * images: folder for images (such as scanned faces)

There is also an extra folder added called ``example_scripts``. In here you can upload and find all example scripts made for prototyping and testing.
