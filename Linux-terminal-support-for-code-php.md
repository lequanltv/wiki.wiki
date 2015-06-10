**open progoram**

> sudo [program] eg: sudo eclipse  

**install deb linux**

**cap quyen truy cap file** 

>sudo chmod 777 /var/www/vocab/logs/log.txt

> sudo dpkg -i cd /home/pc-mobiway/Desktop/opera-stable_29.0.1795.47_amd64.deb 

**apache2**

> sudo service apache2 start

> sudo service apache2 stop

**Search keywork in project**

> cd....  _tro den thu muc project_

> grep textsearch * -rin

Things to know when developing with VietEd

---------------------------------------------------------------------------------------------------------

# **1. Basic Linux commands**
   - ENV bắt đầu bằng $ : $HOME, $PATH 
   - rm files (*) -rf (Recursive, Force)
   - ls -alh,
   - cd: cd $edx , 
         cd ../../../
         cd -
   -  mkdir -p
   - chmod 777 file, chmod 777 dir -R, 
       Ignore mode changes in git: `git config core.filemode false`
   - **grep & pipe**
      grep "vote_story_success" * -rin (recursive/case-Insensitive/line Number) | grep "js"

      grep 'icon' * -rin | grep phtml > log . After less log to view detail log file
   - less / zless (binary)
   - tail : tail -f logs/log.txt
   - Reverse command search (Search history): Ctrl + R
   - Find file: find . -name "regex" 
   - clear content file terminal: sudo vim ...  va :1,$d


   **Advanced**
   - ln -s src dest : Symlink
   - file file.txt : inspect a file type    

   **Shortcuts**
   - Terminal : New termnal : Ctrl + Shift + T, Close : Ctrl + Shift + W,  (tương tự Firefox)
   - Scroll Up trong 1 term: Shift + PageUp, 
   - Go to next terminal : Ctrl + Pageup/Down (Giống firefox)
   - off touchpad: sudo modprobe -r psmouse
   - on touchpad: sudo modprobe psmouse
   - Show time on bar: sudo apt-get install indicator-datetime
   
# **2. Basic Eclipse short cuts**

   - Giống Firefox:  Ctrl + W tắt file, Ctrl + PageUp/Down
   - Function/Methods Outline : Ctrl + O
   - Mở 1 file: (Copy từ dev info ấn chữ ` => file path => Ctrl C => togo eclipse : "Alt + F" => . => Ctrl + V
   - Go to last Edit : Ctrl + Q
   - Go to previous/next opened File : Alt + <-/->
   - Go to line #x : Ctrl + L
   - Delete current word : Ctrl+Shift+Backspace
   - When find more project `project ->properties->PhpInclude`


# **3. Github**

 - download code
	`git clone`
 - status
	`git status`
 - add
	`git add *
	git add path(modified)`
 - commit
	`git commit -a -m 'comment commit'
	git commit path(file need commit).`
 - pull	
	`git pull (download file server if modified server)`
 - push
	`git push (up to server)`

 - hot key
   B, N
-------------------------------------------------------------------------
1. apt-get install PACKAGENAME
2. apt-cache search PACKAGENAME


# 1. install OS software

    apache2,
    php5,
    php5-dev,
    mongodb-server,
    redis-server,
    php5-pear (php-pear),
    apache2-lib-modphp,
    php5-gd,
`
http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/

## with ubuntu 13.04 + we need commands

    sudo apt-get install apache2
    sudo apt-get install libapache2-mod-php5

    sudo apt-get install php5
    sudo apt-get install php5-dev
    sudo apt-get install php-pear
    sudo apt-get install php5-mongo
    sudo apt-get install php5-json ( for json response )
    sudo apt-get install php5-gd (resize image)
    sudo apt-get install mongodb-server
    sudo apt-get install redis-server
    sudo apt-get install sendmail


## with ubuntu 13.10 upgrade from 13.04 
we have some changed from 2.2 to 2.4
when u upgraded apache 2.2 to 2.4 , all *.ini files has changed , so we need reconfig all *.ini file
- all config files in `/etc/php5/conf.d` 

        cd /etc/php5/conf.d

then( this dir need `redis.ini` and `mongo.ini`, if they doesn't exit , lets use this command for make new file)

        sudo touch redis.ini
        sudo touch mongo.ini

in `redis.ini` add this line `extension=redis.so` 
in `mongo.ini` add there lines

    extension=mongo.so
    mongo.auto_reconnect = true
    mongo.allow_persistent = On
    mongo.max_persistent = -1
    mongo.max_connections = -1
    ;mongo.default_host = www.example.com
    mongo.default_port = 42
    mongo.chunk_size = 1024
    mongo.cmd = "$"


# 2. Config apache
goto `/etc/apache2/mods-available`
enable mods with commands

    sudo a2enmod rewrite
    sudo a2enmod headers


## with apache 2.4
add this line `Require all granted` into all vhost files , at `/etc/apache2/sites-available`
 - insert into <Document></Document>

# 3. Config PHP
goto `/etc/php5/conf.d/php.ini` then add this line into php.ini
    `short_open_tag=On` - php short tag that's allow you use  `<?` tag , ultil full tag `<?php`
if not eixtst: sudo cp /etc/php5/cli/php.int /etc/php5/conf.d/php.ini

# 4. Config vhost fun.local
add `fun.local` (copy from `/fun/misc/fun.local` to `/etc/apache2/sites-available`)
    a2ensite fun.local
add "127.0.0.1 fun.local" to /etc/hosts -> 
    `sudo service network-manager restart` -"not yes test.."(Mr.hoang: restart networking)
then restart apache-service
    `sudo service apache2 restart`

# 5. Install php modules/extensions/driver

 https://github.com/mongodb/mongo-php-driver
 goto `mongo-php-driver`
   
    phpize
    ./configure
    make
    sudo make install

    sudo gedit /etc/php5/conf.d/php.ini 
    ### add 2 line
    extension=mongo.so
    extension=redis.so

# 6.Install github for Ubuntu

In commands line type this
    `sudo apt-get install git`

# 7. Install redis extension -> https://github.com/nicolasff/phpredis
clone phpredis to everywhere that's shortest file_location you got then go to that location.
In phpredis location type some command for building source to php extension ( .so filetype)
##another way to install redis server

`git clone https://github.com/nicolasff/phpredis`
 goto `phpredis folder`
type commands

    phpize
    ./configure
    make
    make test
    make install
  
# 8. Setup mongoDB custom version
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
    sudo apt-get update
    sudo apt-get install mongodb-org
    apt-get install mongodb-org=2.6.0 mongodb-org-server=2.6.0 mongodb-org-shell=2.6.0 mongodb-org-mongos=2.6.0 mongodb-org-tools=2.6.0

    sudo service mongod start

# 9 . Sample vhost file

    <VirtualHost *:80>
    ServerName inventory.local
    DocumentRoot /home/steve/Code/git/fun/public
    <Directory />
         Options            FollowSymLinks
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    <Directory "/home/steve/Code/git/fun/public">
         Options            Indexes  FollowSymLinks
         AllowOverride None
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    AccessFileName     .htaccess
    SetEnv CODENAME fun
    SetEnv SITE inventory
    SetEnv LAYOUT inventory
    SetENV ROUTES inventory
    SetENV PERMISSIONS inventory
    SetENV DEFINES inventory
    SetENV DATABASE inventory
    SetEnv LANGUAGE en
    </VirtualHost>



# 9 . Sample vhost file
    
    terminal: cd /etc/apache2/sites-available/
    Create file: example.local.conf
    like as:

    <VirtualHost *:80>
    ServerName inventory.local
    DocumentRoot /home/steve/Code/git/fun/public
    <Directory />
         Options            FollowSymLinks
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    <Directory "/home/steve/Code/git/fun/public">
         Options            Indexes  FollowSymLinks
         AllowOverride None
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    AccessFileName     .htaccess
    SetEnv CODENAME fun
    SetEnv SITE inventory
    SetEnv LAYOUT inventory
    SetENV ROUTES inventory
    SetENV PERMISSIONS inventory
    SetENV DEFINES inventory
    SetENV DATABASE inventory
    SetEnv LANGUAGE en
    </VirtualHost>


      terminal: sudo a2ensite example.local.conf
      Edit file hosts
      terminal: sudo vim /etc/hosts
      add line: 127.0.0.1 example.local
      terminal: sudo service apache2 restart

#10 . Install PhpFirebug & Firebug (FireFox)
Download http://www.firephp.org/DownloadRelease/FirePHPLibrary-FirePHPCore-0.3.2
copy forder 'FirePHPCore' to '/var/www/fun/library'



