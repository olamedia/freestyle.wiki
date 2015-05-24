This framework uses single script (`bootstrap.php` further on in wiki, you can use any name in your project) as the entry point.
To rewrite requests you wish to, refer to the your webserver (apache, nginx etc) reference.

**Apache example:**
`.htaccess`
```
RewriteEngine On
RewriteBase / 
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule .* bootstrap.php [L,QSA]
```

**`/bootstrap.php`**
```php
require __DIR__.'/freestyle/src/autoload.php';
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

