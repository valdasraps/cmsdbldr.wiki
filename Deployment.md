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