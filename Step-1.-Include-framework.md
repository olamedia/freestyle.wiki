The `freestyle/src/autoload.php` script is a simplest way to load framework classes.
Include this script as shown below (operator include/reqiure/include_once/require_once doesn't matter)

**`bootstrap.php`**
```php
<?php
require __DIR__.'/freestyle/src/autoload.php';
// now you can use any classes provided by the framework
```
