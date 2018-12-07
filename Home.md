# How to configure TangoSourceDistribution on Ubuntu 18.04LTS

Thanks to **[@bourtemb](https://github.com/bourtemb)** for this info!

Run configure command:

`sudo ../configure --prefix=/home/reynald/install/tango --without-zlib --enable-mariadb --with-mysql-admin=root --with-mariadbclient-include="/usr/include/mysql" --with-mariadbclient-lib="/usr/lib/x86_64-linux-gnu" --enable-dbcreate --enable-dbserver=yes`

Output should look like:
```
Configuration (tango):

	Source code location:   ..
	Version:                9.3.2
	Compiler:               gcc,g++

	OMNIORB PATH:           /usr/local
	OMNIORB VERSION:        

	ZMQ PATH:               /usr
	ZMQ VERSION:            4.2.5

	JAVA PATH:              
	JAVA VERSION:           10.0.1

	MARIADB CLIENT LIB:  -L/usr/lib/x86_64-linux-gnu -lmariadb
	MARIADB VERSION:     10.1.29-MariaDB
	MARIADB CONNECTION:  OK

build:
	libraries:              yes
	java application:       no
	access control server:	yes
	database server:        yes
	database schema create: yes
```

