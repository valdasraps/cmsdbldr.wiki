### Get latest RPM

```
wget `wget -qO- https://api.github.com/repos/valdasraps/cmsdbldr/releases/latest | grep browser_download_url | sed "s/.*\(https.*\.rpm\).*/\1/g"`
```