Controllers are optional as everything, and very powerful.

Front controller is one which recieves all the requests.

**Example `bootstrap.php`**
```php
<?php
require __DIR__.'/freestyle/src/autoload.php';
freestyle\modulesLoader::create(__DIR__.'/modules');
frontController::run('/');
```

**Example `frontController.php`**
```php
<?php

class frontController extends freestyle\controller{
    public function show(){
        echo 'Hello World!';
    }
}
```

Usually, front controllers just redirects request to another controllers instead of processing it.

**Example `frontController.php`**
```php
<?php

class frontController extends freestyle\controller{
    public function show(){
        echo 'This is the front page!';
    }
    public function initMyAction(){
        $this->runController('myActionController');
    }
}
```