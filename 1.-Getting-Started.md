# Installation

The Codegea framework has some system requirements that are:

* PHP >= 7.1.3
* OpenSSL PHP Extension
* PDO PHP Extension
* JSON PHP Extension

## Installing Codegea

Codegea utilizes [Composer](https://getcomposer.org/) to manage its dependencies. So, before using Codegea, make sure you have Composer installed on your machine.

```
composer create-project codegea/codegea
```

## Web Server Configuration
### Pretty URLs
**Apache**
Codegea includes an .htaccess file that is used to provide URLs without the front-end index.php driver on the route. Before running Codegea with Apache, be sure to enable the mod_rewrite module so that the server complies with the .htaccess file.

If he sees that the .htaccess file does not exist, create it and write the following:
```
<IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
        Options -MultiViews
    </IfModule>
    RewriteEngine On
    # Redirect Trailing Slashes If Not A Folder...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)/$ /$1 [L,R=301]
    # Handle Front Controller...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
    # Handle Authorization Header
    RewriteCond %{HTTP:Authorization} .
    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
    Options -Indexes
</IfModule>
```