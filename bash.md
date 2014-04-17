## Contend Linux tools
* [Home](https://github.com/kernt/linuxtools/wiki)

# Bash tools
* [Apparix](https://github.com/kernt/linuxtools/wiki/Apparix)
*

## Helpful tools (external) 
* [shellscriptbuilder](https://github.com/mpingu/shellscriptbuilder/blob/master/scriptbuilder.sh)


## Bash template for header

## Environment for bash script
* Variables for your Header
     * $DATE
     * $VERSION


##  cat for your bash script to configure Mysql. 

cat << EOF|mysql -u root -p

CREATE DATABASE icinga;

GRANT USAGE ON *.* TO 'icinga'@'localhost' IDENTIFIED BY 'icinga' WITH MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0;

GRANT SELECT , INSERT , UPDATE , DELETE ON icinga.* TO 'icinga'@'localhost';

FLUSH PRIVILEGES ;
EOF