**`/bootstrap.php`**
```php
require __DIR__.'/freestyle/autoloader.php'; // TODO
require __DIR__.'/controllers/frontController.php';

frontController::run('/');
```

**`/controllers/frontController.php`**
```php
<?php

class frontController extends freestyle\controller{
    public function show(){
        echo 'Hello World!';
    }
}
```

**`/.htaccess`**
```
RewriteEngine On
RewriteBase / 
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule .* bootstrap.php [L,QSA]
```