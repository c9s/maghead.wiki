The record instance (domain object) provides few methods to help you get the correct data.

To get the current key of the record (primary key):

```php
$id = $record->getKey();
```

To check if an instance has key:

```php
if ($record->hasKey()) {
   ...
}
```

To get the name of the primary key:

```php
$field = $record->getKeyName();
var_dump($field);  // => string "id"
```

To get the data stash:

```php
$data = $record->getData();
```

To override the data loaded in the properties:

```php
$record->setData([
   'email' => 'timcook@apple.com',
   'first_name' => 'Tim',
   'last_name' => 'Cook',
]);
```