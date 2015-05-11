After cloning YAFF to the destination of your choice you have to run [composer](https://getcomposer.org/) in order to install all dependencies

* install the following packages on your linux installation `apt-get install apache2 php5 php5-curl git php5-sqlite`
* go to the root folder of YAFF where you have to save [composer.phar](https://getcomposer.org/download/) file
* execute `php composer.phar install`
* execute `vendor\bin\doctrine.php.bat orm:schema-tool:update --force`