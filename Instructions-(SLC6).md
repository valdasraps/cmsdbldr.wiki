### Get latest RPM
* Go to [https://github.com/valdasraps/cmsdbldr/releases/latest](https://github.com/valdasraps/cmsdbldr/releases/latest)
* Find and download latest RPM, i.e. cmsdbldr-0.0.7-1.noarch.rpm
### Install prerequisites
```
sudo yum install gcc httpd incron java-1.8.0-oracle mod_proxy_uwsgi python-devel
```
### Install application
```
sudo rpm -i cmsdbldr-0.0.7-1.noarch.rpm
```
### Service maintenance
```
sudo /sbin/service cmsdbldr status
sudo /sbin/service cmsdbldr start
sudo /sbin/service cmsdbldr restart
sudo /sbin/service cmsdbldr stop
```
### Detector-database maintenance