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

mkdir dbspool
ln -s /home/dbspool/logs dbspool/logs
ln -s /home/dbspool/state dbspool/state
ln -s /home/dbspool/data dbspool/spool
```