After cloning YAFF to the destination of your choice you have to run [composer](https://getcomposer.org/) in order to install all dependencies
* go to the root folder of YAFF where you have to save [composer.phar](https://getcomposer.org/download/) file
* execute `php composer.phar install`
* execute `vendor\bin\doctrine.php.bat orm:schema-tool:update --force`