### Preparation
```
# uncomment %wheel line in /etc/sudoers if needed
sudo useradd dbspool
sudo gpasswd wheel -a dbspool
sudo useradd dbguru
sudo yum install incron
sudo /sbin/service incrond start
```
### DB Spool
```
sudo su - dbspool

SUBDET=gem
DATABASE=int2r
mkdir -p data/$SUBDET/$DATABASE logs/$SUBDET/$DATABASE state/$SUBDET/$DATABASE
chmod 775 $HOME
chmod -R 775 data state logs
chmod -R 777 data/$SUBDET/$DATABASE
sudo chgrp dbguru data/$SUBDET/$DATABASE logs/$SUBDET/$DATABASE state/$SUBDET/$DATABASE
```
### DB Guru
```
sudo su - dbguru

SUBDET=gem
DATABASE=int2r
mkdir app dbspool work soft logs
ln -s /home/dbspool/logs dbspool/logs
ln -s /home/dbspool/state dbspool/state
ln -s /home/dbspool/data dbspool/spool
cd app
wget --no-check-certificate https://raw.githubusercontent.com/valdasraps/cmsdbldr/master/src/release/resources/process.sh
chmod +x process.sh
wget --no-check-certificate https://raw.githubusercontent.com/valdasraps/cmsdbldr/master/src/release/resources/cmsdbldr.sh
chmod +x cmsdbldr.sh
wget --no-check-certificate https://raw.githubusercontent.com/valdasraps/cmsdbldr/master/src/release/resources/gem_int2r.properties
mv gem_int2r.properties ${SUBDET}_${DATABASE}.properties
vim ${SUBDET}_${DATABASE}.properties
wget --no-check-certificate "`curl https://github.com/valdasraps/cmsdbldr/releases/latest -s -L -I -o /dev/null -w '%{url_effective}'`/cmsdbldr.jar"
incrontab -e
/home/dbspool/data/${SUBDET}/${DATABASE} IN_CREATE,IN_MOVED_TO /home/dbguru/app/process.sh /home/dbspool/data/${SUBDET}/${DATABASE}/$# >>/home/dbguru/logs/process.log 2>&1
```
### Instructions

Copy xml or zip file to spool area
```
scp filename.xml username@$MACHINE:/home/dbspool/data/$SUBDET/$DATABASE
```
Check state of the job (0 - success, not 0 - error, No such file or directory - pending)
```
scp username@$MACHINE:/home/dbspool/state/$SUBDET/$DATABASE/filename.xml /dev/stdout
```
Job log
```
scp username@$MACHINE:/home/dbspool/logs/$SUBDET/$DATABASE/filename.xml /dev/stdout | less
```
Examples:
```
scp GEM_TestConditions_DataLoad_Examp1.xml valdo@gem-machine-a:/home/dbspool/data/int2r
scp valdo@gem-machine-a:/home/dbspool/state/int2r/GEM_TestConditions_DataLoad_Examp1.xml /dev/stdout
scp valdo@gem-machine-a:/home/dbspool/logs/int2r/GEM_TestConditions_DataLoad_Examp1.xml /dev/stdout | less
```