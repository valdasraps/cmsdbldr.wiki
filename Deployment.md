### DB Spool
```
sudo useradd dbspool
sudo su - dbspool
mkdir -p data/hgee/int2r
mkdir -p state/hgee/int2r
mkdir -p logs/hgee/int2r
chmod 775 $HOME
chmod -R 775 data state logs
chmod -R 777 data/hgee/int2r
chmod -R 777 state/hgee/int2r
chmod -R 777 logs/hgee/int2r
```
### DB Guru
```
sudo yum install incron
sudo useradd dbguru
sudo su - dbguru
mkdir dbspool
ln -s /home/dbspool/logs dbspool/logs
ln -s /home/dbspool/state dbspool/state
ln -s /home/dbspool/data dbspool/spool
```