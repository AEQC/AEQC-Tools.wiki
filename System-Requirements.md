System Requirements:

AEQC scripts are written in bash shell and python languages. You have to create an user sysop on your Linux server. Scripts have been tested successfully on the following Linux systems:

Fedora release 9 (Sulphur) Fedora release 12 (Constantine) Fedora release 13 (Goddard)

To know the release of your system Fedora enter “cat /etc/release” in your shell window. You also need to install the following python module: python-matplotlib-0.99.1.2-4.fc13.i686 et numpy-1.3.0-9.fc13.i686.

If you need to install some usefull tools as : unzip, vim, rsync, curl, just use the system command yum (or apt-get):

(root)> yum install unzip
(root)> apt-get install unzip

The package "work_qc_v1.3.zip" that i provided includes some compiled miniseed tools from others packages :

julday, calday, sdrsplit and qmerge commands from the package PASSOF-2010-311.i686.rpm (PASSCAL Software).
dataselect, msrepack and msview commands from the package "dataselect-3.4.tar" (IRIS-DMC Software). check_file and extr_file commands from the package seiscomp-2.5.2006.104.tar (GFZ Software).

2/ "Work_qc" directory of AEQC scripts:

AEQC tools are based in a particular structure directory. There is a global directory called "work_qc". This directory has to be in the sysop localhost home. Scripts in this directory manage all the steps of the control quality procedure.  

Log as sysop user and uncompress the "work_qc_v1.3.zip" package in /home/sysop with the following command: "unzip work_qc_v1.3.zip". You will have this type of directories structure: