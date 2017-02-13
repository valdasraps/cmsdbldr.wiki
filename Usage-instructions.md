There are 2 ways to use DB Loader for file uploading.
### 1. File copying
The most basic service usage is copying files into special location and waiting for it to be processed by monitoring status and log files, i.e. copying for ctp detector int2r database on ctpps-machine-a loader
```
# Copying file for loading:
scp somefile.xml ctpps-machine-a:/home/dbspool/spool/ctp/int2r

# Looking for status (0 - OK, other - error)
scp ctpps-machine-a:/home/dbspool/state/ctp/int2r/somefile.xml /dev/stdout

# Logs
scp ctpps-machine-a:/home/dbspool/logs/ctp/int2r/somefile.xml /dev/stdout | less
```
Real example:
```
scp GEM_TestConditions_DataLoad_Examp1.xml ctpps-machine-a:/home/dbspool/spool/ctp/int2r
scp ctpps-machine-a:/home/dbspool/state/ctp/int2r/GEM_TestConditions_DataLoad_Examp1.xml /dev/stdout
scp ctpps-machine-a:/home/dbspool/logs/ctp/int2r/GEM_TestConditions_DataLoad_Examp1.xml /dev/stdout | less
```
### 2. Script
Script usage is simpler and preferable way to use the service.
First you need to get the script once
```
wget https://raw.githubusercontent.com/valdasraps/cmsdbldr/master/src/main/python/cmsdbldr_client.py
```
Look into the script options:
```
$ python cmsdbldr_client.py --help
Usage: cmsdbldr_client.py [-h HOST] [-p PORT] [-u USER] -k KEY -d DET -b DAT FILE [FILE]

Options:
  -h, --help            show this help message and exit
  -H HOST, --host=HOST  service HOST (default: localhost)
  -p PORT, --port=PORT  service PORT (default: 80)
  -u USER, --user=USER  uploading USER (default: valdo)
  -f FOLDER, --folder=FOLDER
                        application FOLDER (default: cmsdbldr)
  -k KEY, --key=KEY     service KEY
  -d DET, --det=DET     DETECTOR indicator
  -b DAT, --dat=DAT     DATABASE indicator
  -q, --quiet           Do not print error, just return its code. OK = 0
```
Simple usage example:
```
python cmsdbldr_client.py -H ctpps-machine-a -k secret-key -d ctp -b int2r data.xml
```
You need to know the `secret key` from the service admin.