Welcome to the Wiki

## Feature roadmap

1. Permissions on filters (disallow filters when key is missing?)
1. Order on diff functions: diff(numeric), dist(geo), diff(date)
1. Security better explained (csrf, cors)
1. Test case for NaN float
1. Detect DB version to adjust tests for features "binary", "spatial" and (in the future) "json".
1. Upsert support on edit
1. Proxy for set of API's
1. Multi-schema support (as alternative for multi-database)
1. Travis integration

## Ideas for related projects

1. Some form of JWT token support (see: https://github.com/mevdschee/php-api-auth)
1. Port to .net core (C#) (see: https://github.com/mevdschee/core-data-api)
1. Port to .net (C#) (see: https://github.com/mevdschee/data-api-dot-net)
1. Port to Go (see: https://github.com/mevdschee/go-crud-api)
1. Port to Java (see: https://github.com/mevdschee/java-crud-api)
1. Port to NodeJs (see: https://github.com/mevdschee/js-crud-api)
1. Stored procedure API (see: https://github.com/mevdschee/php-sp-api)
1. PHP CRUD application (see: https://github.com/mevdschee/php-crud-ui)
1. Vue.js CRUD application (see: https://github.com/mevdschee/vue-crud-ui)

## VM installation

Ubuntu 12/14/16

    Use mini.iso
    Choose LAMP+PostgreSQL packages
    sudo apt-get install nano git
    sudo apt-get install php-dom php-zip (ubuntu 16 only)
    git clone https://github.com/mevdschee/php-crud-api.git
    cd php-crud-api
    mysql -uroot -proot
      CREATE DATABASE `php-crud-api`;
      exit
    cp tests/Config.php.dist tests/Config.php
    nano tests/Config.php
      'hostname' => 'localhost',
      'username' => 'root',
      'password' => 'root',
      'database' => 'php-crud-api',
    wget https://getcomposer.org/composer.phar
    php composer.phar install
    vendor/phpunit/phpunit/phpunit

Debian 7/8

    Use netinst.iso
    Choose nothing but system tools
    sudo apt-get install git

Centos 6/7

    Use minimal.iso (not netinst.iso)
    vi /etc/sysconfig/network-scripts/ifcfg-eth0
      ONBOOT="yes"
      NM_CONTROLLED="no"
    yum install nano git -y

    