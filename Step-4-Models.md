# Model definition
```php
<?php
class myModel extends freestyle\model{
}
```
That's all... Let's connect it to the database:
# Database (postgresql example)
```php
<?php
freestyle\pgLink::create("host=localhost port=5432 dbname=mydatabase user=myusername password=mypassword");
```
## Set name
```php
<?php
freestyle\pgLink::create("host=localhost port=5432 dbname=mydatabase user=myusername password=mypassword")
    ->setName('mydb')
    ;
```
## Get it
```php
<?php
freestyle\link::getInstance('mydb');
```
## Bind classes to certain tables
```php
<?php
freestyle\link::getInstance('mydb')
    ->register('myModel', 'my_table')
    ->register('myModel2', 'my_table2', [
        'id' => [
            'primaryKey' => true,
            'auto' => true // sequence or uuid, something that should be set automatically
        ]
    ])
    ;
```


