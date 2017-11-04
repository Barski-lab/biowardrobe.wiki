  Locate a php.ini file. Usually for OpenSUSE 13.2 it is located /etc/php5/apache2 directory and for MacOS X it is located /etc/php.ini.
In php.ini file find section [Date] and defines the default time zone, for instance, Eastern Time Zone:
```language="ruby"
[Date]
;# Defines the default timezone used by the date functions
;# http://php.net/date.timezone
date.timezone = 'EST'
```
Also check the [MySQL]/[MySQLi] section, for local connection you have setup @default_socket@
* OpenSUSE 13.2
```language="ruby"
[MySQL]
;# Default socket name for local MySQL connects.  If empty, uses the built-in
;# MySQL defaults.
;# http://php.net/mysql.default-socket
mysql.default_socket = 
[MySQLi]
;# Default socket name for local MySQL connects.  If empty, uses the built-in
;# MySQL defaults.
;# http://php.net/mysqli.default-socket
mysqli.default_socket = 
```
* MacOS X
```language="ruby"
[MySQL]
;# Default socket name for local MySQL connects.  If empty, uses the built-in
;# MySQL defaults.
;# http://php.net/mysql.default-socket
mysql.default_socket = /var/mysql/mysql.sock
[MySQLi]
;# Default socket name for local MySQL connects.  If empty, uses the built-in
;# MySQL defaults.
;# http://php.net/mysqli.default-socket
mysqli.default_socket = /var/mysql/mysql.sock
```