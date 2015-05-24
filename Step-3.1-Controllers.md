# URL Path
Front controller receives `base path` from calling `::run('/app/')` method with the first argument.
Each controller strips `base path` from the beginning of `request path`. Resulting `relative path` gets splitted by slashes `/`. The first segment is used as `action`.

# Basic Methods
If there was no segments (base=request), the following methods will be used, if found:

`public function init(){}`

`public function show(){}`

Else, the `action` is added to the right, with capitalized first letter:

`public function initSomeAction(){}`

`public function showSomeAction(){}`

```php
<?php

class myController extends freestyle\controller{
    public function initForum(){
        $this->runController('forumController');
    }
    public function show(){
        echo 'Index page';
    }
}
```

# Hierarchy
When using $this->runController('myChildController') call, the current `action` is added to the `base path` and passed to the called controller.
