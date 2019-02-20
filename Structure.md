# Structure of the Mira robot

For the Mira robot we decided on making a quit simple but strong folder structure which looks a bit like this:


![Structure image](https://i.imgur.com/8WlYZxf.png "Structure image")

In the image above you see we are using rasbianlite. We decided this because it´s an easy and fast to use operating system.

In the root of the raspberry pi we have the ``main.py``. This python script is the heart of the code. In the root folder there is also a folder called modules, which is the folder where all the modules we made are located in. For example the facial recognition python code can be found here. If there is a module with multiple files it will have it's own folder.

After that we have folder called libraries which will have all the libraries needed to control the hardware.

We also have a data folder which will be used to save .txt or .csv files to read for the python programs. In here we can also add folders for images data such as scanned face images.
