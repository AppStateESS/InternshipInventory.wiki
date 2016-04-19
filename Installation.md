# How to Install Internship Inventory

From scratch, here's the steps to install Internship Inventory
## phpWebsite
First, [install phpWebsite](https://github.com/AppStateESS/phpwebsite). Internship Inventory is a module (one of many others) for the phpWebsite Content Management System.

```$ git clone https://github.com/AppStateESS/phpwebsite.git phpwebsite```

In your web browser, visit phpWebsite's index.html to start the installation process. Follow its steps to configure the database (must be a Postgresql database, not MySQL) and create an administrative user.

### Themes
Download any custom themes for phpWebsite that you may need and place them in the `phpwebsite/themes/` directory. Set this theme as the active theme from the Layout module's themes tab inside phpWebsite's Control Panel.

## Internship Inventory
Clone Internship Inventory into phpWebsite's module directory.
```
$ cd phpwebsite/mod/
$ git clone https://github.com/AppStateESS/InternshipInventory.git intern
```

### Extra Dependencies
There are several external dependencies that need to be installed. Change to the Internship Inventory module's directory to install them.

```
$ cd intern
```

[Download Composer](https://getcomposer.org/download/) and use it to install dependencies:
```
$ php composer.phar install
```

Make sure you have [NodeJS installed](https://nodejs.org/en/download/), and use NPM to install javascript dependencies:
```
$ npm install
```

[Install Bower via NPM](http://bower.io/#install-bower), and install Bower dependencies:
```
$ npm install -g bower
$ bower install
```

## Extra Postgresql Setup
The fuzzy searching features require the [`fuzzystrmatch`](http://www.postgresql.org/docs/9.1/static/fuzzystrmatch.html) module for postgresql.
```
$ sudo yum install postgresql-contrib
$ sudo service postgresql restart
```

Then, on the Postges console:
```
intern=# create extension fuzzystrmatch;
```

## Install the Internship Inventory Module into phpWebsite
Finally, in your web browser, go to the phpWebsite control panel. Then access the Boost module and on the 'Other Modules' tab, click the install link next to Internship Inventory to install the module into phpWebsite.

Then copy the Internship Inventory's sample configuration file into phpWebsite's `inc` directory.
If it doesn't exist, create the `inc` directory in phpWebsite's base directory:
```
$ mkdir inc
```
Copy the configuration file:
```
$ cp mod/intern/inc/intern_defines.php ./inc/
```