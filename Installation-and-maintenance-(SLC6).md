### Get latest RPM

* Go to [https://github.com/valdasraps/cmsdbldr/releases/latest](https://github.com/valdasraps/cmsdbldr/releases/latest)
* Find and download latest RPM, i.e. cmsdbldr-0.0.7-1.noarch.rpm

### Install prerequisites
```
sudo yum install gcc httpd incron java-1.8.0-oracle mod_proxy_uwsgi python-devel
```
Not required but if you need the standard CERN tnsnames.ora do the following
```
sudo yum --enablerepo=slc6-cernonly update
sudo yum install oracle-instantclient-tnsnames.ora
```
In some closed networks, like p5 might not work.
### Install application
```
sudo rpm -i cmsdbldr-0.0.8-1.noarch.rpm
```
### Remove application
```
sudo rpm -e cmsdbldr
```
### Service maintenance
cmsdbldr service operations:
```
sudo /sbin/service cmsdbldr status
sudo /sbin/service cmsdbldr start
sudo /sbin/service cmsdbldr restart
sudo /sbin/service cmsdbldr stop
```
incrond and httpd services need to be started too:
```
sudo /sbin/service incrond start
sudo /sbin/service httpd start
```
Http access point log:
```
sudo less /var/cmsdbldr/uwsgi.log
```
Jobs log (since 0.0.8):
```
sudo less /var/cmsdbldr/jobs.log
```
It lists data file submissions by time points to the location of work folder, i.e.
```
2017-02-13 18:15:08.397524	/var/cmsdbldr/work/gem/int2r/ZDCTable_A.xml-WdmiyX
2017-02-13 18:17:20.316071	/var/cmsdbldr/work/gem/int2r/ZDCTable_A.xml-RoGjxt
```
where `/var/cmsdbldr/work/gem/int2r/ZDCTable_A.xml-RoGjxt` is the folder where submitted data file and dbloader logs can be found.
### Service configuration
Service configuration file is placed in `/opt/cmsdbldr/bin/config.py`, to edit it execute:
```
sudo vim /opt/cmsdbldr/bin/config.py
```
The only option so far is the `HTTP_PASSWORD` which is used to check payloads sent via HTTP service.
To find out the password please use
```
grep HTTP_PASSWORD /opt/cmsdbldr/bin/config.py
```
### Detector-database configuration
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
To remove detector-database configuration just type (configuration file will not be removed):
```
sudo /opt/cmsdbldr/bin/tool.sh -r gem int2r
sudo /sbin/service cmsdbldr restart
```
### Detecor-dabatase configuration parameters
Below is the list of configuration parameters for `/opt/cmsdbldr/properties/[detector]_[database].properties` files.

* url: target database URL, can be a simple TNS name or full description
* username: Oracle DB account name to use for loader (writer)
* password: username password
* root-part-id: ID of root part, usually 1000
* condition-core-schema: name of condition core schema, usually in the form of CMS_[det]_CORE_COND
* condition-ext-schema: name of condition extension schema, usually in the form of CMS_[det]_[detector]_COND
* construct-core-schema: name of construct core schema, usually in the form of CMS_[det]_CORE_CONSTRUCT
* construct-ext-schema: name of construct extension schema, usually in the form of CMS_[det]_[detector]_CONSTRUCT
* managemnt-core-schema: name of management core schema, usually in the form of CMS_[det]_CORE_MANAGEMNT
* iov-core-schema: name of IOV core schema, usually in the form of CMS_[det]_CORE_IOV_MGMNT
* attribute-core-schema: name of attribute core schema, usually in the form of CMS_[det]_CORE_ATTRIBUTE
* log-level: logging level, one of (ERROR, WARN, INFO, DEBUG)

#### Example configuration file
```
url=INT2R_LB
username=CMS_CTP_PRTTYPE_CTPPS_WRITER
password=blablabla
root-part-id=1000
condition-core-schema=CMS_CTP_CORE_COND
condition-ext-schema=CMS_CTP_CTPPS_COND
construct-core-schema=CMS_CTP_CORE_CONSTRUCT
construct-ext-schema=CMS_CTP_CTPPS_CONSTRUCT
managemnt-core-schema=CMS_CTP_CORE_MANAGEMNT
iov-core-schema=CMS_CTP_CORE_IOV_MGMNT
attribute-core-schema=CMS_CTP_CORE_ATTRIBUTE
log-level=INFO
```