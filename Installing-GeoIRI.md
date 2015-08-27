## System requirements

GeoIRI has been tested on both Linux and Windows.

In order to set up the GeoIRI API, the following software need to be installed.

* Web server:
  * [Apache HTTP Server](http://httpd.apache.org/)
* Server-side scripting language:
  * [PHP](http://php.net/)
* Database and geometry engine:
  * [PostgreSQL](http://www.postgresql.org/)
  * [PostGIS](http://postgis.net/)
* Extensions and libraries used by GeoIRI:
  * [MDB2](http://pear.php.net/package/MDB2/): to connect to the database.
  * [conNeg](https://github.com/ptlis/conneg): to manage content negotiation.
  * [EasyRdf](http://www.easyrdf.org/) + [ML/JSON-LD](https://github.com/lanthaler/JsonLD): to generate the N3, Turtle, N-Triples, and JSON-LD RDF serialisations.

## Installation instructions

The content of the [`demo/`](/andrea-perego/geoiri/blob/master/demo/) folder can be used to easily set up the GeoIRI API.

### Configuring Apache

GeoIRI requires the [`mod_rewrite`](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) module to be enabled.

Other directives are specified in the [`demo/.htaccess`](/andrea-perego/geoiri/blob/master/demo/.htaccess) file.

### Create a PostGIS-enabled database

GeoIRI uses PostGIS only to return geometries in different encodings, and it does not store any content. A database is however needed to use PostGIS functionalities. 

The following commands show how to create a PostGIS-enabled database for GeoIRI. The example uses `geoiri` for both the user name and the database name. 

NB: Don't forget to replace `ChooseYourPassword` with the password you would like to use for your GeoIRI database.

```bash
$ su postgres
$ psql
postgres=# CREATE ROLE geoiri LOGIN PASSWORD 'ChooseYourPassword' SUPERUSER INHERIT CREATEDB NOCREATEROLE ;
postgres=# CREATE DATABASE geoiri WITH OWNER = geoiri ENCODING = 'UTF8';
postgres=# \connect geoiri
postgres=# CREATE EXTENSION postgis;;
postgres=# \q
```

### Installing MDB2

Install [MDB2](http://pear.php.net/manual/en/package.database.mdb2.intro.php) via [PEAR](http://pear.php.net/), along with the `MDB2#pgsql` driver:

```bash
$ pear install MDB2
$ pear install MDB2#pgsql
```

Instructions on how to install PEAR can be found [here](http://pear.php.net/manual/en/installation.getting.php).

### Setting up the GeoIRI API

Folder [`demo/`](/andrea-perego/geoiri/blob/master/demo/) includes all what is needed to set up a working GeoIRI API. Basically, what you have to do is to copy the folder's content somewhere in the document root of the HTTP server, and to specify some configuration parameters. 

In the following instructions, we use as document root `/var/www/`, and we suppose that the content of the [`demo/`](/andrea-perego/geoiri/blob/master/demo/) folder is copied to `/var/www/geoiri/`, and that PostgreSQL and PostGIS are installed on the same machine used for GeoIRI.

1. Move to folder [`/var/www/geoiri/lib/composer`](/andrea-perego/geoiri/blob/master/demo/lib/composer/), and follow the instructions of the [`README.md`](/andrea-perego/geoiri/blob/master/demo/lib/composer/README.md) file to install the libraries required by GeoIRI
1. Open file [`/var/www/geoiri/geometry/index.php`](/andrea-perego/geoiri/blob/master/demo/geometry/index.php) and set the connection parameters to the database by modifying accordingly the following lines:

  ````php
  // The name of the database
  $database = 'geoiri';
  // The username of the database owner
  $username = 'geoiri';
  // The password of the database owner
  $password = 'ThePasswordYouChose';
  // The database host specification: hostname[:port]
  $hostspec = 'localhost';
  ````
1. Open file [`/var/www/geoiri/.htaccess`](/andrea-perego/geoiri/blob/master/demo/.htaccess) and modify directive <code>RewriteBase</code> by specifying the absolute path from the document root to the GeoIRI folder:

  ````apache
  RewriteBase /geoiri/
  ````

If all has gone well, you should be able to see the GeoIRI welcome page here:

<pre><a href="http://localhost/geoiri/">http://localhost/geoiri/</a></pre>

![](https://github.com/andrea-perego/geoiri/blob/master/screenshots/geoiri-home.png)

To check whether the API is working, try this GeoIRI:

<pre><a href="http://localhost/geoiri/id/geometry/4326/point(0_40)">http://localhost/geoiri/id/geometry/4326/point(0_40)</a></pre>

![](https://github.com/andrea-perego/geoiri/blob/master/screenshots/geoiri-geometry-point-example.png)