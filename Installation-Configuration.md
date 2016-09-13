**Python Installation**
These are quick install instructions for Windows. Updated instructions will be added for Mac OS X at a later date. 
Download and install python 2.7 
NOTE: You must not install Python 3.0 as the Selenium2Library (a key part of Robot Framework) is not fully compatible with Python 3.0
    Download: https://www.python.org/ftp/python/2.7.12/python-2.7.12.amd64.msi
Run the downloaded .msi file
If given the option, make sure to install Python for all users
Note: The remainder of the instructions assume you installed python in the default location

Add Python to the system path

1 Windows Menu -> Right click on Computer -> Properties - > Advanced System Settings -> Environment Variables
2 Under System Variables, click on "Path" and then "Edit". 
3 Add the following to the end of Variable Value:
;C:\Python27;C:\Python27\Scripts
Note: If you had to add Path, remove the first ;
4 Click “Ok”	 
 
**Upgrade pip to the latest version**
Open a windows command prompt window and run the following:
python –m pip install –U pip
This should upgrade pip to the latest version
Install Robot Framework
In a Windows command prompt window run the following:
pip install robotframework
Install Selenium2Library
In a Windows command prompt window run the following:
pip install robotframework-selenium2Library