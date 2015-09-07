Welcome to the AEQC-Tools wiki!

AEQC  TOOLS
CONTROL QUALITY  OF MINISEED DATA

WITH AUTOMATIC  DATA RETRIEVING AND DATA CORRECTION
FOR SEISMOGICAL STATIONS BASED ON EQUIPMENTS
 BALER14/BALER44/PCFOX 
                

 AEQC scripts can analyze miniseed data in an SDS archive with 24h files. It sends reports by emails and   makes timeline graphics to help the user to have an overview of the data quality. It detects  problems of gaps, overlaps, frequency and integrity in miniseed files. 

  These scripts can also correct and complete the local data with a  SDS archive if there is a remote data source like a  baler14 or a  baler44. This type of equipment is found   in seismological stations based on kinemetrics equipment. 

 An adaptation has been performed recently for PCFOX equipment. The PCFOX is an embedded Linux machine with  the Seiscomp software installed . Now  the scripts support also this data source.

 AEQC scripts have been installed in June 2011 at the Observatory of the Piton de la Fournaise in the isle of Reunion (OVPF). The stations profiles files provided with this package are configured for the following OVPF stations: CRA, GPS, GBS, GPN, FOR, FLR, RVL, HDL, FJS and SNE.

 This documentation gives  explanations about how to install the AEQC scripts on a Linux machine. It gives also some information about the steps of the control quality process.         


Table of Contents

1/ System requirements......................................................................................1

2/ "Work_qc" directory of  AEQC scripts.......................................................2

3/ Stations profiles files......................................................................................4

4/ Work stations directories of  AEQC scripts.................................................7

5/ The crontab daily process.............................................................................11

6/  Install  the crontab of sysop user...............................................................14

7/ Identify  the  AEQC process while running..............................................17
1/ System Requirements:

 AEQC scripts are written in bash shell and python languages. You have to create an user sysop on your Linux server.  Scripts  have been tested successfully on the  following  Linux systems:

Fedora release 9 (Sulphur) 
Fedora release 12 (Constantine)
Fedora release 13 (Goddard)

To know the release of your system Fedora enter “cat /etc/*release*” in your shell window.  You also need to install the following python module: python-matplotlib-0.99.1.2-4.fc13.i686 et numpy-1.3.0-9.fc13.i686. 

 If you need to install some usefull tools as : unzip, vim, rsync, curl, just use the system command yum (or apt-get): 

(root)> yum install unzip  
(root)> apt-get install unzip

The package "work_qc_v1.3.zip" that i provided includes some compiled  miniseed tools from others packages :

 julday, calday, sdrsplit and qmerge  commands from the  package PASSOF-2010-311.i686.rpm (PASSCAL Software).    
dataselect, msrepack and msview commands  from the package  "dataselect-3.4.tar" (IRIS-DMC Software).
 check_file and extr_file  commands from the package seiscomp-2.5.2006.104.tar  (GFZ Software).


 2/ "Work_qc" directory of  AEQC scripts:

    AEQC tools are based in a particular structure directory. There is a global directory called "work_qc". This directory has to be in the sysop localhost home. Scripts in this directory manage all the steps of the control quality procedure.  

 Log as sysop user and uncompress the "work_qc_v1.3.zip" package in /home/sysop with the following command: "unzip work_qc_v1.3.zip".  You will have this type of directories structure:

 











 The bin directory contains the miniseed tools and other compiled commands which are needed by the qc scripts. The logs directory contains the log files of the daily qc process. It has launched every day by the sysop crontab. The temp directory contains temporary files generated during treatments. The tools directory contains the qc scripts. Go under /home/sysop/work_qc/tools/ae_tools and list the files, below  there is a  functionality  summary  of each source :

ae_qc_calcul_dates_v1.2.sh ---> This module  is used for dates calculation.
-------------------------------------------------------------------------------------------------------------------
ae_qc_global_steps_process_v1.42.sh ---> It is a dependency source of the bash script cron_qc_ae_v2.22.sh.
-------------------------------------------------------------------------------------------------------------------
read_cfg_file_v1.0.sh ---> It  is a dependency source of the script  cron_qc_ae_v2.2.sh.
-------------------------------------------------------------------------------------------------------------------
ae_qc_ms_copy_v1.3.1.sh ---> This bash script is a  powerful miniseed utility which is used to make data copy between the different directories.
-------------------------------------------------------------------------------------------------------------------
ae_qc_ms_view_v1.1.1.py ---> This python program draws timeline graphics. It needs the following modules installed on the local server: python-matplotlib-0.99.1.2-4.fc13.i686 et numpy-1.3.0-9.fc13.i686. 
-------------------------------------------------------------------------------------------------------------------
cron_qc_ae_v2.22.sh ---> This module  manages the work flow data  between: qc, work and raw data directories. It also  manages the timeline creation and  the different steps of the  qc process: analyze, reports, retrieving and data correction  for each station in  the stations profiles files.
-------------------------------------------------------------------------------------------------------------------
cron_stations_profil_v1.0.sh ---> A dependency bash source of cron_qc_ae_v2.22.sh.
-------------------------------------------------------------------------------------------------------------------
get_data.sh ---> This script manages the copy flow of the qc data to a directory on a remote  server.  
-------------------------------------------------------------------------------------------------------------------
kill_aeqc_process.sh ---> It  kills all current AEQC  process. 
-------------------------------------------------------------------------------------------------------------------
kill_cronqc_process.sh  ---> It kills the current AEQC crontab process.
-------------------------------------------------------------------------------------------------------------------
lock_cron ---> This file is used to lock the current crontab process. It avoids  to launch two time the AEQC crontab process to prevent  data files collisions. 
-------------------------------------------------------------------------------------------------------------------
make_aeqc_dir_stations_v1.0.sh  ---> This script is used to create and to install  the stations work directories. It installs all  stations which are in the stations configurations files.  
-------------------------------------------------------------------------------------------------------------------
source1_aeqc_dir_stations.sh ---> A dependency source of  make_aeqc_dir_stations_v1.0.sh.
-------------------------------------------------------------------------------------------------------------------
source2_aeqc_dir_stations.sh ---> A dependency source of make_aeqc_dir_stations_v1.0.sh. 
-------------------------------------------------------------------------------------------------------------------
source3_aeqc_dir_stations.sh ---> A dependency source of make_aeqc_dir_stations_v1.0.sh.
-------------------------------------------------------------------------------------------------------------------
stations1.cfg, stations2.cfg, stations3.cfg and  stations4.cfg contains the default  profiles configurations of the  OVPF stations. 
-------------------------------------------------------------------------------------------------------------------
stations_ae_tools ---> This directory contains the scripts copy  used in the stations directories. It's  a dependency of the script  make_aeqc_dir_stations_v1.0.sh.

 3/ Stations profiles files:

      Under the /home/sysop/work_qc/tools/ae_tools/.  There is 4  default profiles of stations :
     
               -stations1.cfg
               -stations2.cfg 
               -stations3.cfg
               -stations4.cfg
 
  cfg  files contains the default configuration  of the OVPF stations. I have wrote this default configurations files with information provided  by the observatory team.  You can create 10 profiles configurations  files: stations0.cfg, ... , stations9.cfg.

 For example stations CRA, GPS and  HDL are in the profile "stations1.cfg", will be processed in the same time. In general profile contains stations which works on the same telemetry network. Of course  stations profiles can be modified  if you need to add or to remove a station, or if you want to change a specific parameter field.  Get a look in fields of  the  file "stations1.cfg" :

#############################_NEW_WORK_STATION_###############################
ENABLE MAKE_QC
CRA STATION (WORK_STATION_DIR)
PF NETWORK
00 LOCATION
192.168.11.10:6383 IP_ADDRESS
5k LIMIT_BANDWIDTH
BALER44 SOURCE_DATA
SDS ARCHIVE_DIRECTORY_STRUCTURE
yes AUTO_RETRIEVING_CORRECTION
1 LOOP_CORRECTION
SER RETRIEVING_MODE
RESET TASKS_LIST_MODE
yes TEST_BATTERY
11.5 VOLT
M0 MODE_DATE
NONE START_DATE
90 END_DATE
HHE_HHN_HHZ CHANNELS
boissier@univ-reunion.fr,sismo@pitondecoco.ipgp.jussieu.fr  EMAILS
PF_REPORT EMAILS_TITLE -NO SPACE !
/home/sysop/CRA/work_qc WORK_STATION_DIR
/data/sysop/archive_work/archive WORK_ARCHIVE_DIR
/data/sysop/correction_buffer   WORK_BUFFER_DIR
/data/sysop/timeline_work WORK_TIMELINE_DIR
no CREATE_YEAR_TIMELINE
no CREATE_PREV_YEAR_TIMELINE    
1 DISPLAY_FORMAT  
sysop@localhost WORK_DATA_SERVER
/exports/sensors/DonneesAcquisition/Sismo/MINISEED_CURRENT RAW_DATA_DIR
sysop@pitonbleu RAW_DATA_SERVER 
/data/MINISEED_VALIDE QC_DATA_DIR
sysop@localhost QC_DATA_SERVER
10 BACK_LOGS_DAYS_TO_KEEP
#############################_NEW_WORK_STATION_###############################
ENABLE MAKE_QC
GPS STATION  (WORK_STATION_DIR)
PF NETWORK
...
There is a IP_ADDRESS field, a NETWORK field etc...Fields names are very intuitive:  

ENABLE MAKE_QC  ---> ENABLE/DISABLE  QC  procedures on the data of the station CRA
-------------------------------------------------------------------------------------------------------------------
 CRA STATION ---> The name of the station CRA.
-------------------------------------------------------------------------------------------------------------------
PF NETWORK ---> The network of the station.
-------------------------------------------------------------------------------------------------------------------
00 LOCATION ---> The location code of the station, put NONE if there is no location code.
-------------------------------------------------------------------------------------------------------------------
192.168.11.10:6383 IP_ADDRESS ---> The IP address of the source data. 
-------------------------------------------------------------------------------------------------------------------
5k LIMIT_BANDWIDTH ---> Define the limit bandwidth  in kb/s for retrieving the missed data. In general the value 5k have been tested with the OVPF team and is adapted for stations based on BALER44. For stations based on SEISCOMPV2 please put a bandwidth of 1k.
-------------------------------------------------------------------------------------------------------------------
BALER44 SOURCE_DATA ---> Define the remote equipment source  for retrieving the missed data.  Supported equipments : BALER14, BALER44 and SEISCOMPV2 (PCFOX).
-------------------------------------------------------------------------------------------------------------------
yes  AUTO_RETRIEVING_CORRECTION ---> Enable (yes) or disable  (no)  an automatic data  retrieving  with data correction. 
-------------------------------------------------------------------------------------------------------------------
 1 LOOP_CORRECTION ---> Define the recursivity for the correction algorithm. For a low bandwidth  it's recommended to put the value 1.  Authorized values are 1 to 3.
-------------------------------------------------------------------------------------------------------------------
SER RETRIEVING_MOD ---> Define the station  retrieving mode, the authorized mode are SER (serial) and PAR (parallel). In SER mode, the CRA station process isn't put in background. In our example CRA data process has to be finished before passing  to the next GPS station treatment. In PAR mode, the CRA data process is put in  background and  the system directly passes to the next station.
-------------------------------------------------------------------------------------------------------------------
RESET TASKS_LIST_MODE ---> Define the way to treat the data gaps to retrieve. If the mode 
is RESET each data gap is considered as new if it appears again after a retrieving. It's not the case in the KEEP mode, this data gap will be considered retrieved and will not be take in account again.  AEQC scripts are still in the phase test, please keep for the moment the RESET mode in this field for all stations...
-------------------------------------------------------------------------------------------------------------------
yes TEST_BATTERY ---> Define if the system checks the voltage value before retrieving the missed data (yes/no). At this time only work with stations based on BALER44 and BALER14 equipments.
-------------------------------------------------------------------------------------------------------------------
11.5 VOLT ---> Define the voltage limit for enabling  or disabling the retrieving missed data. No effect if TEST_BATTERY  field contains "no".
-------------------------------------------------------------------------------------------------------------------
M0 MODE_DATE ---> Define the mode date. Values authorized are M0, M1 et M2. With M0 mode, user gives the number days back of the analyze period. With M1 mode, user gives dates in the fields START_DATE and END_DATE with yyyy.mm.dd format. With M2 mode, user gives dates in the fields START_DATE and END_DATE with yyyy.dddd format. These three types of date formats are very useful and allow to work on old data archive.  
-------------------------------------------------------------------------------------------------------------------
NONE START_DATE ---> Start date of the analyze period. In case of M0 mode put NONE.
-------------------------------------------------------------------------------------------------------------------
90 END_DATE ---> The end date of  analyze period. In case of M0 mode, put the number of days in this field.
-------------------------------------------------------------------------------------------------------------------
HHE_HHN_HHZ CHANNELS ---> Specify the name of the  station channels to analyze don't forget to put underscore between it !
-------------------------------------------------------------------------------------------------------------------
 boissier@univ-reunion.fr,sismo@pitondecoco.ipgp.jussieu.fr  EMAILS ---> This field contains two emails address. In our case the sender is boissier@univ-reunion.fr and the receptor is  sismo@pitondecoco.ipgp.jussieu.fr. The  data analyze reports of the CRA  station will be sent to this email address. To disable  sending  mails put NONE in the field.
-------------------------------------------------------------------------------------------------------------------
PF_REPORT EMAILS_TITLE -NO SPACE ! ---> The subject title of emails reports.
-------------------------------------------------------------------------------------------------------------------
/home/sysop/CRA/work_qc WORK_STATION_DIR ---> This field contains the work directory of the CRA station. Always include the directory  "/work_qc" after the name of the station !
-------------------------------------------------------------------------------------------------------------------
/data/sysop/archive_work/archive WORK_ARCHIVE_DIR ---> Define the work archive directory. This directory  has to contain the station data  to analyze. 
-------------------------------------------------------------------------------------------------------------------
/data/sysop/correction_buffer   WORK_BUFFER_DIR ---> Define the work buffer directory. This directory will contains the retrieved  data and the corrected data.
-------------------------------------------------------------------------------------------------------------------
/data/sysop/timeline_work WORK_TIMELINE_DIR ---> Define the path directory where the timeline will  be put. 
-------------------------------------------------------------------------------------------------------------------
no CREATE_YEAR_TIMELINE ---> Enable (yes) or disable (no) the timeline graphics generation for the current year and current station . 
-------------------------------------------------------------------------------------------------------------------
no CREATE_PREV_YEAR_TIMELINE ---> When the user  specify a period of time between 2 years, example 2011.320  to 2012.030, it is also necessary to update  the timeline graphic of year 2011.  This parameter enables or disables the timeline generation of the previous year...
-------------------------------------------------------------------------------------------------------------------
1 DISPLAY_FORMAT ---> Specify  the desired output format for timeline graphics. Keep 1
in this field if you use the HHE, HHN & HHZ channels in the CHANNELS  field.
-------------------------------------------------------------------------------------------------------------------
sysop@localhost WORK_DATA_SERVER ---> Specify the user and the server  where are the work data directories.  Note this server has to be localhost and it is recommended to keep also the user sysop.
-------------------------------------------------------------------------------------------------------------------
/exports/sensors/DonneesAcquisition/Sismo/MINISEED_CURRENT RAW_DATA_DIR ---> Specify the raw data directory. The data of  the work archive directory is copied from the raw data directory.
-------------------------------------------------------------------------------------------------------------------
sysop@pitonbleu RAW_DATA_SERVER ---> Specify the raw data server where is the raw data directory. Don't forget to create SSH keys for an access  between the localhost server and the raw data server.
-------------------------------------------------------------------------------------------------------------------
/data/MINISEED_VALIDE QC_DATA_DIR ---> Specify the qc data directory  where the qc scripts will put the corrected and completed data.
-------------------------------------------------------------------------------------------------------------------
sysop@localhost QC_DATA_SERVER ---> Specify the qc data server where is  the qc data directory. This server can be a remote server, not a necessary the localhost.  If it's a remote server don't forget to create SSH keys for an access  between the localhost server and the qc data server.
-------------------------------------------------------------------------------------------------------------------
10 BACK_LOGS_DAYS_TO_KEEP ---> Define the numbers days of logs files to keep in the 
stations directories :  STATION/work_qc/logs

4/ Work stations directories of  AEQC scripts:

  The script "make_aeqc_dir_stations_v1.0.sh"  has to be executed once for the first installation or after a modification of the stations profiles files.
 Before you have  to create the directory /data/sysop owning by the user sysop.  You also have to create an rsa key to communicate without password between the work_data_server and qc_data_server and between the qc_data_server and the raw_data_server. On  qc_data_server  use this command: 
>ssh-keygen -d 
And copie the content of home/sysop/.ssh/id_dsa.pub at the end of /home/sysop/.ssh/authorized_keys2 on the  qc_data_server and raw_data_server.  Do the same thing with  other servers. You have to note that these servers are the servers configured in the stations profiles.
 The scripts "make_aeqc_dir_stations_v1.0.sh"  needs to stop  all current  qc process: it  kills  ae_qc* and cron_qc* process.  It reads the stations profiles files and creates for each station a work directory. This work directory is similar than the work_qc directory:








 











  The bin directory contains the miniseed tools and other compiled commands which are needed: it's a copy of the directory /home/sysop/work_qc/bin. The logs directory contains the log files  of scripts which made data analyze, data retrieving and data correction. The reports directory contains a copy of sent reports. The tasks directory contains  the tasks list of the data that needed to be retrieved and corrected. The temp directory contains temporary files generated during the station data process. The tools directory contains the  station qc scripts. 
  Before continuing,  you have to check if the directory /home/sysop/bin exists. And if it's included in your profile path by entering the bash command: "echo $PATH". If it's not the case you have to create it and to declare it in your .bashrc profile file.
  Go under /home/sysop/work_qc/tools/ae_tools and  enter "bash make_aeqc_dir_stations_v1.0.sh  clean". The "clean" argument enables the program to clean  the logs directory, the reports directory, the tasks directory and the temp directory in case of the station work directory already exist. Below a snapshot of the output shell after running the script : 

----------------------------------------------------------------------------------------------

[sysop@saigon ae_tools]$ bash make_aeqc_dir_stations.sh clean
## make_aeqc_dir_stations.sh v1.0, AISSAOUI IPGP February 2012 
## THIS SCRIPT CREATE THE WORK DIRECTORIES STATIONS FOR EACH 
## STATION IN THE STATIONS CONFIGURATIONS FILES. 
## THE CONFIGURATION FILES MUST BE IN THE GLOBAL PROCESS DIRECTORY:
/home/sysop/work_qc/tools/ae_tools/stations?.cfg
## !! AND YOU HAVE TO BE IN THIS DIRECTORY FOR USING THIS SCRIPT !!
---------> NOW  ALL AEQC PROCESS WILL BE KILLED <-----------------
                  ~~~~~~~~~~~~~~~~~~~~  
Do you want to continu ? (yes/no) :  yes
------------------------------------------------------------------
Kill all aeqc process :
*********************************************************************
# KILL THE PREVIOUS PROCESS CRONTAB cron_qc* -USER sysop             
*********************************************************************
process = sysop 18370 18368 0 23:43 pts/1 00:00:00 grep cron_qc
process = 18373
Retry with kill -9 18373 to be sure there will no be a problem...
./kill_cronqc_process.sh: line 10: kill: (18373) - Aucun processus de ce type
*********************************************************************
END ./kill_cronqc_process.sh...
*********************************************************************
**************************************************************************
 Kill all ae_qc* process                                                  
**************************************************************************
process = 11793 18378
killing  11793
18378
Retry with kill -9 11793
18378 to be sure there will no be a problem...
*********************************************************************
END ./kill_aeqc_process.sh... 
*********************************************************************
------------------------------------------------------------------
Press any key to continue or Ctrl-C to exit... 
----> FOUND: station in stations?.cfg profils files.
FIELD --- STATION=CRA
FIELD --- WORK_STATION_DIR=/home/sysop/CRA/work_qc
/home/sysop/CRA already exist...
/home/sysop/CRA/work_qc already exist...
Check the structure directories in /home/sysop/CRA/work_qc ...
/home/sysop/CRA/work_qc/logs directory is already exists !
clean files in the /home/sysop/CRA/work_qc/logs/* directory
/home/sysop/CRA/work_qc/reports directory is already exists !
clean files in the /home/sysop/CRA/work_qc/reports/* directory
/home/sysop/CRA/work_qc/tasks directory is already exists !
/home/sysop/CRA/work_qc/temp directory is already exists !
clean files in the /home/sysop/CRA/work_qc/temp/* directory
/home/sysop/CRA/work_qc/bin directory is already exists !
Copy binary tools from /home/sysop/work_qc/bin/* to /home/sysop/CRA/work_qc/bin/
/home/sysop/CRA/work_qc/tools directory is already exists !
Copy bash tools from ./stations_ae_tools/* to  /home/sysop/CRA/work_qc/tools/
Directories of CRA have been installed successfully !
~~~~~~~~~~~~~~~~~~~~~~~~~
Press any key to continue or Ctrl-C to exit... 
~~~~~~~~~~~~~~~~~~~~~~~~~
----> FOUND: work_archive_dir of CRA in stations?.cfg profils files.
FIELD --- WORK_ARCHIVE_DIR=/data/sysop/archive_work/archive
/data/sysop/archive_work already exist...
/data/sysop/archive_work/archive already exist...
~~~~~~~~~~~~~~~~~~~~~~~~~
----> FOUND: work_buffer_dir of CRA in stations?.cfg profils files.
FIELD --- WORK_BUFFER_DIR=/data/sysop/correction_buffer
/data/sysop/correction_buffer already exist...
/data/sysop/correction_buffer/work  already exist...
/data/sysop/correction_buffer/archive  already exist...
~~~~~~~~~~~~~~~~~~~~~~~~~
----> FOUND: work_timeline_dir of CRA in stations?.cfg profils files.
FIELD --- WORK_TIMELINE_DIR=/data/sysop/timeline_work
/data/sysop/timeline_work already exist...
/data/sysop/timeline_work/report already exist...
/data/sysop/timeline_work/temp already exist...
/data/sysop/timeline_work/timeline already exist...
~~~~~~~~~~~~~~~~~~~~~~~~~
----> FOUND: work_data_server of CRA in stations?.cfg profils files.
FIELD --- WORK_DATA_SERVER=sysop@localhost
string=localhost
The sysop@localhost is localhost, OK !
------------------------------------------------------------------
Press any key to continue or Ctrl-C to exit... 

----------------------------------------------------------------------------------------------

  Just follow instruction, if needed you  can exit the program with Ctrl-C keys. Get a look in the  /home/sysop/work_qc/CRA/tools/ae_tools directory of the station CRA, below  there is a  functionality  summary  of each source: 


ae_qc_baler44_step2_v1.7.sh  ---> The data retrieving and data correction module of stations based on the baler44 data source,  need  the ftp and http port  opened in the network.
-------------------------------------------------------------------------------------------------------------------
ae_qc_baler44_step2_http_v1.75.sh --> The data retrieving and data correction module of stations based on the baler44 data source,  need  only  http port  opened in the network.
-------------------------------------------------------------------------------------------------------------------
ae_qc_baler14_step2_v1.7.sh ---> The data retrieving and data correction module of stations based on the baler44 data source,  need  http port  opened in the network.
-------------------------------------------------------------------------------------------------------------------
ae_qc_calcul_dates_v1.2.sh ---> It  is used for dates calculation.
-------------------------------------------------------------------------------------------------------------------
ae_qc_report_v1.62.sh ---> It makes data analyze, sends emails reports and creates the tasks list of the data that need to be retrieved and corrected.
-------------------------------------------------------------------------------------------------------------------
ae_qc_retrieve_step1_v1.4.sh ---> A dependency of ae_qc_retrieve_steps_process_v1.5.sh
-------------------------------------------------------------------------------------------------------------------
ae_qc_retrieve_steps_process_v1.51.sh ---> It synchronizes the steps of the qc  process for one station. 
-------------------------------------------------------------------------------------------------------------------
ae_qc_seiscomp_step2_v1.95.sh ---> The data retrieving and data correction module of stations based on the PCFOX (SEISCOMPV2) data source .
-------------------------------------------------------------------------------------------------------------------
  

5/  The crontab  daily process:

   In a way, the script  cron_qc_ae_v2.22.sh  in the global directory /home/sysop/work_qc/tools /ae_tools/ manages all the steps of  the AEQC process:
  
- It copies the needed data between the different directories  (cf Fig.1 ).
- It  generates timeline for each stations   (cf Fig.2)
- It launches the different  process of the data  by launching  the corresponding scripts in the 
  work directories of the stations ( example of report  cf Fig.3, cf Fig.4 )
- It updates the corrected data in the different directories.

        


















***************************************************************************************
Quality Control IPOC Data script Version 1.62 15 Mars 2012 AISSAOUI -IPGP Paris
   Script : /home/sysop/GBS/work_qc/tools/ae_tools/ae_qc_report_v1.62.sh
 Log File : /home/sysop/GBS/work_qc/logs/131.2012/PF/GBS/HHN.D/2012.041_2012.130/ae_qc_report_v1.62.log
OPEN-Thu May 10 16:41:33 UTC 2012
/home/sysop/GBS/work_qc/reports/131.2012/PF/GBS/HHN.D/2012.041_2012.130/qc_report_summary.D
The number of days= 90
START DATE (MM/DD/AAAA) = 02/10/12 041.2012
END DATE (MM/DD/AAAA) = 05/09/12 130.2012
command check_file:  Version 114.2004   ***
command qmerge    : version 1.4.45 (2009.189)   ***
  -----------------------------------------------------------------------------------  
Serveur =PITONGOYAVE
STATION: GBS *Files: /data/sysop/archive_work/archive/2012/PF/GBS/HHN.D/
_______________________________________________________________________________________
 Total Files.............: = GBS/HHN.D = 90 ***
 Missed Files............: = GBS/HHN.D = 0 ***
 Corrupeted Files........: = GBS/HHN.D = 0 ***
 Files with config error.: = GBS/HHN.D = 0 ***
 Total Gaps/Overlaps.....: = GBS/HHN.D = 1  ***
 Total Time GAP(s).......: = GBS/HHN.D = 635    ***
 GAP(%)..................: = GBS/HHN.D = 0    ***
 Total Time Overlap(s)...: = GBS/HHN.D = 0    ***
      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~          
   HHN.D/PF.GBS.00.HHN.D.2012.123_______HHN.D/PF.GBS.00.HHN.D.2012.124
   #_CHECK=_FILE_OK._______#_CHECK=_FILE_OK.
__!GAP=2012-5-3_8:1:5_to_2012-5-3 8:11:40=635s
#_CHECKING_NOT_OK
      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~          
   HHN.D/PF.GBS.00.HHN.D.2012.124_______HHN.D/PF.GBS.00.HHN.D.2012.125
   #_CHECK=_FILE_OK._______#_CHECK=_FILE_OK.
__!GAP=2012-5-3_8:1:5_to_2012-5-3 8:11:40=635s
#_CHECKING_NOT_OK
      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~          
   HHN.D/PF.GBS.00.HHN.D.2012.130_______HHN.D/PF.GBS.00.HHN.D.2012.131
   #_CHECK=_FILE_OK._______#_CHECK=_NO_FILE_!
#_CHECKING_OK
      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~          
CLOSE-Thu May 10 16:51:47 UTC 2012
******************************************************************************************





6/  Configure the crontab of sysop user:

  To activate  the daily qc process on the data stations  you have to insert this lines in the sysop crontab:

  -------------------------------------------------------------------------------------------------------------------
PATH=/home/sysop/bin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/home/sysop/bin 
SHELL=/bin/bash # depend de l'environnement local

00 03  * * * /bin/bash /home/sysop/work_qc/tools/ae_tools/get_data.sh >& /home/sysop/work_qc/tools/ae_tools/get_data.log

10 09 * * * /bin/bash /home/sysop/work_qc/tools/ae_tools/kill_cronqc_process.sh >&  /home/sysop/work_qc/tools/ae_tools/kill_cronqc_process.log

30 08 * * * /usr/bin/perl /home/sysop/bin/cleanMseed_VALIDE.pl -d 110  > /dev/null 2>&1

12 09 * * * /bin/bash /home/sysop/work_qc/tools/ae_tools/cron_qc_ae_v2.22.sh /home/sysop/work_qc   ALL >&  /home/sysop/work_qc/tools/ae_tools/cron_qc_ae_v2.22.log
  -------------------------------------------------------------------------------------------------------------------
 At 3:00 AM, the script  get_data.sh is launched by the crontab of the user sysop; get_data.sh just copies  the data of the /data/MINISEED_VALIDE (here our qc data directory)  to another directory: sysop@pitonbleu:/data/MINISEED_VALIDE/exports/sensors/DonneesAcquisition/Sismo/MINISEED_AEQC.

This copy is made  for an internal use of the OVPF. If you  remove this line it doesn't affect the global AEQC process  but it can affect the other treatments of the observatory so keep it. 

 At 9:00 AM, the script kill_cronqc_process.sh  kills the  current  AEQC crontab  process, launched by the previously crontab.

At  9:02 AM, The script cron_qc_ae_v2.22.sh is launched.

At 10:52 AM, the script  "cleanMseed_VALIDE.pl" cleans the qc data directory by removed the  files  which are outside of the  range date configuration. Like the script  get_data.sh, cleanMseed_VALIDE.pl  is used for an internal use of the observatory. If you  remove this line it doesn't affect the global AEQC process but it can affect the other treatments therefore keep it. 

7/  Identify  the  AEQC process while running:

 To check if the  script cron_qc_ae_v2.22.sh  has been launched, just enter this command in your bash shell window:  "ps -eaf | grep cron_qc". To know what this process is doing just enter this command: 
"cat /home/sysop/work_qc/tools/ae_tools/cron_qc_ae_v2.22.log | tail -n 20".See below a snapshot of the pitongoyave shell window:

----------------------------------------------------------------------------------------------
[sysop@pitongoyave ~]$ ps -eaf | grep cron_qc
sysop     9251  9211  0 09:55 pts/2    00:00:00 grep cron_qc
sysop    21382 21381  0 09:02 ? 00:00:00 /bin/sh -c  /bin/bash/home/sysop/work_qc/tools/ae_tools/cron_qc_ae_v2.22.sh /home/sysop/work_qc  ALL >&  /home/sysop/work_qc/tools/ae_tools/cron_qc_ae_v2.22.log
----------------------------------------------------------------------------------------------

This shell output shows that there is  a running  process of the  script  "cron_qc_ae_v2.22.sh"
with a PID 21382. And the log file is /home/sysop/work_qc/tools/ae_tools/cron_qc_ae_v2.22.log.

To know the index sequence or the position step  which is  being processed by the qc  crontab just 
type this following command:

----------------------------------------------------------------------------------------------
 [sysop@pitongoyave ae_tools]$ cat /home/sysop/work_qc/tools/ae_tools/cron_qc_ae_v2.22.log  | grep STEP 
# STEP 1: Kill all ae_qc* process                                         
# STEP 2: -Draw Timelines                                                 
# STEP 3: -qc data copy dir_buffer_base  => dir_data_base                  
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
# STEP 4: -qc data copy dir_data_base  => qc_data_dir                    
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
_______________________________STEP 1  ANALYSE LINE COMMAND______________ 
# STEP 5: - raw data copy raw_data_dir => dir_data_base                   
_______________________________STEP 1  ANALYSE LINE COMMAND_____________
----------------------------------------------------------------------------------------------

In this example, we can see that the qc crontab is at the position "STEP 5" and it is copying raw data to the work archive directory.

 For example to check if the  GBS station   data is being processed  just enter the command:
    " ps -eaf | grep ae_qc | grep GBS". See below a snapshot of the pitongoyave shell window:

----------------------------------------------------------------------------------------------
[sysop@pitongoyave ae_tools]$ ps -eaf  | grep ae_qc  | grep GBS
sysop  8301 19730  0 11:14 ?   00:00:00 bash /home/sysop/GBS/work_qc/tools/ae_tools/ae_qc_retrieve_steps_process_v1.51.sh GBS PF 00 M0 NONE 90 PITONGOYAVE /data/sysop/archive_work/archive SDS HHE_HHN_HHZ /home/sysop/GBS/work_qc boissier@univ-reunion.fr,sismo@pitondecoco.ipgp.jussieu.fr PF_REPORT /home/sysop/GBS/work_qc/tools/ae_tools/link_qc_tasks.txt /data/sysop/correction_buffer 192.168.11.7:6383 yes 02/14/12 1 BALER44 11.5 5k
sysop    10496  8301  0 11:17 ?        00:00:00 /bin/sh /home/sysop/GBS/work_qc/tools/ae_tools/ae_qc_baler44_step2_v1.7.sh /home/sysop/GBS/work_qc/reports/045.2012/PF/GBS/HHE.D/2011.320_2012.044/qc_tasks_list.D 192.168.11.7:6383 /home/sysop/GBS/work_qc /data/sysop/correction_buffer PF GBS HHE 02/14/12 8301 yes 11.5 5k
[sysop@pitongoyave ae_tools]$  
----------------------------------------------------------------------------------------------

  This shell output shows that there is 2 GBS process which are working on the HHE channel of the GBS data:
   
 /home/sysop/GBS/work_qc/tools/ae_tools/ae_qc_retrieve_steps_process_v1.51.sh,  PID8301
associated with the log file  ae_qc_retrieve_steps_process_v1.51.log
/home/sysop/GBS/work_qc/tools/ae_tools/ae_qc_baler44_step2_v1.7.sh, PID10496 
associated with the log file  ae_tools/ae_qc_baler44_step2_v1.7.log

  We can see that all data process of GBS station run in  the GBS work directory /home/sysop/GBS/. The script  ae_tools/ae_qc_baler44_step2_v1.7.sh is the data  retriever module for baler44 equipments.

  If  we get a look in the log file: 
  "cat  /home/sysop/GBS/work_qc/tools/ae_tools/ae_qc_baler44_step2_v1.7.log | tail  -n 30". See below, a snapshot of the pitongoyave shell window:

----------------------------------------------------------------------------------------------
     0K ....                                                  100% 29.2K=0.2s

2012-02-14 11:18:07 (29.2 KB/s) - `stats.html' saved [5085/5085]

wgetok = 0
IP Baler joignable !
STATUS CHAMP : Input Voltage: 12.30V
STATUS CHAMP1 : 12.30V
STATUS TENSION (v): 12.30
test_tension = 0
 La tension batterie  est ok pour la recuperation > 11.5 (v)
----------------------------------------------------------------------------------------------

 The output shell indicates that the GBS qc process just tested the voltage of the station battery.  The value is superior than the  limit value specified in the GBS configuration profile, therefore the data retrieving is authorized...
                                             
  We have seen that it's very easy to know which AEQC process is running and what it is doing.
 The log files make more easy the debugging of AEQC scripts.

  For editing the stations profiles files "stations?.cfg", just use a standard text editor like "gedit" or "emacs" in Linux system. You have to respect the case and to write the name of directories without  the last slash char at the end of the name :  
/home/sysop/CRA/work_qc/ ---> /home/sysop/CRA/work_qc

       You have also to delete all empty lines at the end of your file. 

 When  there is  a problem of telemetry  on a station, in  the configuration file it's better to put "no" in the field  "AUTO_RETRIEVING_CORRECTION" or to put DISABLE in the field "MAKE_QC". 

 Sometimes you may need to relaunch manually   the qc process for a specified station, before doing that please check and kill all qc process of this station . Please also check   that it's removed from  the current qc crontab, if it's not the  case you will have data collisions when the qc crontab will start processing data of this station. 

 In the global qc process directory  /home/sysop/work_qc/tools  you have to use the following command:

     bash ae_qc_global_steps_process_v1.42.sh   [dir_work_base] [stations_cfg] [server_name]    >&   
     ae_qc_global_steps_process_v1.42.log  &

    For example to relaunch the qc process on the data of the station CRA, enter the following 
  command:

      ae_tools/ae_qc_global_steps_process_v1.42.sh  /home/sysop/work_qc  stations5.cfg   PITONGOYAVE

    Where stations5.cfg is the profile file of the station. This file configuration must contain only the 
  CRA parameters.
  
    Note, under /home/work_qc/tools/ae_tools, you can execute a specific step of the  qc crontab  by 
  using  this syntax:

      bash   cron_qc_ae_v2.22.sh    /home/sysop/work_qc   2
    In this example, the step 2 generate the timeline of the stations configured in the profiles files *.cfg.


