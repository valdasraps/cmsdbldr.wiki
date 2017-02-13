### Manual usage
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
