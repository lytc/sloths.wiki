Install through Composer
1. Install [Composer](https://getcomposer.org/download/) if you has no Composer installed yet.
2. Create composer.json in your root project directory with require lazy framework.
  ```json
  {
    "require": {
      "lazy/lazy": "2.*"
    }
  }
  ```
3. In your root project directory, run ```composer install```
4. Config you web server
  - Apache with .htaccess
    ```htaccess
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} -s [OR]
    RewriteCond %{REQUEST_FILENAME} -l [OR]
    RewriteCond %{REQUEST_FILENAME} -d
    RewriteRule ^.*$ - [NC,L]
    RewriteRule !\.(js|ico|gif|jpg|png|css)$ index.php [NC,L]
    ```
  - Nginx
    ```
    try_files $uri $uri/ /index.php?$args;
    ```
5. Create index.php file in your document root
```php
<?php
require 'vendor/autoload.php';

$application = new Lazy\Application\Application();
$application->get('/', function() {
  echo 'Hello from route "/"';
});
$application->get('/me', function() {
  echo 'Hello from route "/me"';
})
$application->get('/::id', function($id) {
  echo 'Hello from route "//::id"' . PHP_EOL;
  echo 'The id is: ' . $id;
});
$application->run();