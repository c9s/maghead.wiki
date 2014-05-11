```php
use LazyRecord\ConnectionManager;

$dbh = ConnectionManager::getInstance()->getConnection('default'); // which returns a PDO connection object.
```

You may now operate your SQL query with the returned connection as usual:

```php
foreach($dbh->query('SELECT * from FOO') as $row) {
    print_r($row);
}
```

