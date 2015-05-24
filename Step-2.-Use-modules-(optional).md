The purpose of using modules is to separate logic of the large application into small, partially reusable pieces.

Modules basically are named folders, which contains a `module.php` bootstrapping script.
You can look at the framework sources for `module.php` examples.

**Include your `__DIR__.'/modules'` folder (`bootstrap.php` example)**
```php
<?php
require __DIR__.'/freestyle/src/autoload.php';
freestyle\modulesLoader::create(__DIR__.'/modules');
```

**Example `module.php`**
```php
<?php
$autoload = [
    'mynamespace\\myclass' => 'myclass.php',
    'mynamespace\\myclass2' => 'myfolder/myclass2.php'
];

// Here can be database configuration (class<->db.table) code etc.
```

**Example directory structure:**
```
/modules
/modules/mymodule1
/modules/mymodule1/myclass.php
/modules/mymodule1/myfolder/myclass2.php
/modules/mymodule1/module.php
/modules/mymodule2
/modules/mymodule2/myclass3.php
/modules/mymodule2/module.php
```

**Advanced usage:**
```php
<?php
// Overload some modules
freestyle\modulesLoader::create(__DIR__.'/modulesV2');
// Tag to separate overloading (framework itself tagged as 'freestyle')
freestyle\modulesLoader::create(__DIR__.'/blogModules', 'blog');
freestyle\modulesLoader::create(__DIR__.'/forumModules', 'forum');
// Overload only "forum" modules
freestyle\modulesLoader::create(__DIR__.'/forumModulesV2', 'forum');
```