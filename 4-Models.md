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
# Working with
```php
<?php
$m = new myModel();
$m['text'] = 'test';
$m->save(); // simple
```
# Select from database
## Using fields
```php
<?php
$models = myModel::all();
$total = count($models);
foreach ($models as $model){
    // Iterate through all rows
}
$emptyTextCount = count($models->select($models['text']->is('')));
foreach ($models->select($models['text']->is('')) as $model){
    // Iterate through rows with "text" = ''
}
```
