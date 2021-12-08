# How to install MapServer with INSPIRE WCS Extension on Debian 10 (Buster)

### Add backports repository

Create the file `/etc/apt/sources.list.d/buster-backports.list` with the following contents:

```
deb http://deb.debian.org/debian buster-backports main
```

Then update the package cache:

```
# apt update
```

### Install MapServer 7.6.2 from backports repository

```
# apt install -t buster-backports cgi-mapserver libmapserver2 mapserver-bin
```

To check if the installation was successful, check the output of the following command:

```
# mapserv -v 
MapServer version 7.6.2 OUTPUT=PNG OUTPUT=JPEG OUTPUT=KML SUPPORTS=PROJ SUPPORTS=AGG SUPPORTS=FREETYPE SUPPORTS=CAIRO SUPPORTS=SVG_SYMBOLS SUPPORTS=RSVG SUPPORTS=ICONV SUPPORTS=FRIBIDI SUPPORTS=WMS_SERVER SUPPORTS=WMS_CLIENT SUPPORTS=WFS_SERVER SUPPORTS=WFS_CLIENT SUPPORTS=WCS_SERVER SUPPORTS=SOS_SERVER SUPPORTS=FASTCGI SUPPORTS=THREADS SUPPORTS=GEOS SUPPORTS=POINT_Z_M SUPPORTS=PBF INPUT=JPEG INPUT=POSTGIS INPUT=OGR INPUT=GDAL INPUT=SHAPEFILE
```

### Upgrade to MapServer with INSPIRE WCS extension

```
# dpkg -i libmapserver2_7.6.2-inspire-1~bpo10+1_amd64.deb \
mapserver-bin_7.6.2-inspire-1~bpo10+1_amd64.deb \
cgi-mapserver_7.6.2-inspire-1~bpo10+1_amd64.deb
```

To check if the installation was successful, check the output of the following command (the version should now say `7.6.2-inspire`):

```
# mapserv -v 
MapServer version 7.6.2-inspire OUTPUT=PNG OUTPUT=JPEG OUTPUT=KML SUPPORTS=PROJ SUPPORTS=AGG SUPPORTS=FREETYPE SUPPORTS=CAIRO SUPPORTS=SVG_SYMBOLS SUPPORTS=RSVG SUPPORTS=ICONV SUPPORTS=FRIBIDI SUPPORTS=WMS_SERVER SUPPORTS=WMS_CLIENT SUPPORTS=WFS_SERVER SUPPORTS=WFS_CLIENT SUPPORTS=WCS_SERVER SUPPORTS=SOS_SERVER SUPPORTS=FASTCGI SUPPORTS=THREADS SUPPORTS=GEOS SUPPORTS=POINT_Z_M SUPPORTS=PBF INPUT=JPEG INPUT=POSTGIS INPUT=OGR INPUT=GDAL INPUT=SHAPEFILE
```

### Upgrade MapServer with INSPIRE WCS extension to a newer version

To upgrade the installation of MapServer with INSPIRE WCS extensions to a later version, run the `dpkg` command from the previous section with the latest Debian package files (`.deb`) and restart Apache.

### Install Apache + required modules

```
# apt install apache2
```

```
# apt install libapache2-mod-fcgid
# a2endmod headers status
```

### Create Apache configuration for MapServer

Create the file `/etc/apache2/conf-available/mapserver.conf`
* [Template](https://github.com/camptocamp/docker-mapserver/raw/master/runtime/etc/apache2/conf-enabled/mapserver.conf)
* Replace variables (`${XXX}`) by default valus from [Dockerfile](https://github.com/camptocamp/docker-mapserver/raw/master/Dockerfile)
* Activate configuration and restart Apache
```
# a2enconf mapserver
# systemctl restart apache2
```

### Create MapServ wrapper

Create the file `usr/local/bin/mapserv_wrapper`
* [Template](https://github.com/camptocamp/docker-mapserver/raw/master/runtime/usr/local/bin/mapserv_wrapper)
* Replace `/usr/local/bin/mapserv` by `/usr/bin/mapserv` in the script
* Comment out the line `source /tmp/init_env`
* Allow Apache user to run the script
```
$ chown www-data:www-data /usr/local/bin/mapserv_wrapper
$ chmod u+x /usr/local/bin/mapserv_wrapper
```
