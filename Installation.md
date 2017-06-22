Installation - Easy installer for Zabbix
====

Index
----
* 1- Setup database server
* 2- Setup installer
* 3- Run installer
* 4- Run database installer
* 5- Start services and setup frontend

1- Setup database server
----

### Use MariaDB/MySQL
```
$ sudo yum -y install mariadb-server (or mysql-server)
$ sudo systemctl enable mariadb (or mysqld)
$ sudo systemctl start mariadb (or mysqld)
$ /usr/bin/mysql_secure_installation
```

### Use PostgreSQL
```
$ sudo yum -y install postgresql-server
$ sudo PGSETUP_INITDB_OPTIONS="-A trust" postgresql-setup initdb
$ sudo systemctl enable postgresql
$ sudo systemctl start postgresql
```

2- Setup installer
----

### Install 'curl' command
```
$ sudo yum -y install curl
```

### Download installer
```
$ curl -L -O https://github.com/miyo-kzz/inst4zabbix/raw/master/install.sh
$ chmod +x install.sh
```

3- Run installer
----

### Install Zabbix server
```
[Server Host]$ sudo ./install.sh -V VERSION server
```

### (Optional) Install Zabbix agent
```
[Agent Host]$ sudo ./install.sh -V VERSION agent
```

### (Optional) Install Zabbix proxy
```
[Proxy Host]$ sudo ./install.sh -V VERSION proxy
```

### Zabbix server/proxy with Zabbix agent
* If installing with Zabbix agent, use '-a' option.
```
[Server Host]$ sudo ./install.sh -V VERSION -a server
[Proxy Host]$ sudo ./install.sh -V VERSION -a proxy
```

4- Run database installer
----

### Use MariaDB/MySQL
```
[Server Host]$ ./createdb.sh -u root server
[Proxy Host]$ ./createdb.sh -u root proxy
```

* If required password authentication for connection, use '-W' option.  
```$ ./createdb.sh -u root -W server```

### Use PostgreSQL
```
[Server Host]$ ./createdb.sh -p -u postgres server
[Proxy Host]$ ./createdb.sh -p -u postgres proxy
```

5- Start services and setup frontend
----

1. Start services.
```
$ sudo systemctl restart httpd
$ sudo systemctl start zabbix-server
$ sudo systemctl start zabbix-agent
$ sudo systemctl start zabbix-proxy
```

2. Open url for Zabbix web-frontend. (e.g. http://127.0.0.1/zabbix)

3. Setup configuration for web-frontend.

4. Finish.
