### Get latest RPM
* Go to [https://github.com/valdasraps/cmsdbldr/releases/latest](https://github.com/valdasraps/cmsdbldr/releases/latest)
* Find and download latest RPM, i.e. cmsdbldr-0.0.7-1.noarch.rpm
### Install prerequisites
```
sudo yum install gcc httpd incron java-1.8.0-oracle mod_proxy_uwsgi python-devel
sudo yum --enablerepo=slc6-cernonly update
sudo yum install oracle-instantclient-tnsnames.ora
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
### Configuration of detector-database
Application was installed at `/opt/cmsdbldr`. Repositories maintenance tool is `/opt/cmsdbldr/bin/tool.sh`
General usage is `/opt/cmsdbldr/bin/tool.sh -a|-r detector database`. I.e. adding gem int2r target detector-database:
```
sudo /opt/cmsdbldr/bin/tool.sh -a gem int2r
```
Edit detector-database configuration file to include all the parameters (described in a separate section below):
```
sudo vim /opt/cmsdbldr/properties/gem_int2r.properties
```
`/opt/cmsdbldr/properties` folder keeps all detector-database configuration files named as `[detector]_[database].properties`. You can always refer to the files to make changes. After files were changed please restart the service:
```
sudo /sbin/service cmsdbldr restart
```
### Configuration parameters
Below is the list of configuration parameters for `/opt/cmsdbldr/properties/[detector]_[database].properties` files.
```
```