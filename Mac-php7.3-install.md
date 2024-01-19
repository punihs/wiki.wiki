Here are the steps:

1. Add the shivammathur/php tap:
```
brew tap shivammathur/php
```
2. Install PHP 7.3:
```
brew install shivammathur/php/php@7.3
```
3. Verify the Installation:
After the installation is complete, you can verify the installed PHP version:
```
php -v
```
This should display the PHP 7.3 version information.

4. Switch PHP Versions (Optional):
If you need to switch between different PHP versions, you can use the brew link command. For example, to switch to PHP 7.3:

```
brew link --overwrite --force php@7.3
```
Now you should have PHP 7.3 installed on your macOS system. If you encounter any issues or need further assistance, feel free to ask!