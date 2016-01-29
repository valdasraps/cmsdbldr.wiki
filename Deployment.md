### Preparation
```
# uncomment %wheel line in /etc/sudoers if needed
sudo useradd dbspool
sudo gpasswd wheel -a dbspool
sudo useradd dbguru
sudo yum install incron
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
wget https://raw.githubusercontent.com/valdasraps/cmsdbldr/master/src/release/resources/process.sh
chmod +x process.sh
wget https://raw.githubusercontent.com/valdasraps/cmsdbldr/master/src/release/resources/gem_int2r.properties
mv gem_int2r.properties ${SUBDET}_${DATABASE}.properties
vim ${SUBDET}_${DATABASE}.properties
wget "`curl https://github.com/valdasraps/cmsdbldr/releases/latest -s -L -I -o /dev/null -w '%{url_effective}'`/cmsdbldr.jar"
incrontab -e
/home/dbspool/data/${SUBDET}/${DATABASE} IN_CREATE,IN_MOVED_TO /home/dbguru/app/process.sh /home/dbspool/data/${SUBDET}/${DATABASE}/$# >>/home/dbguru/logs/process.log 2>&1

```