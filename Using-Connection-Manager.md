```php
use Maghead\Manager\ConnectionManager;

$dbh = ConnectionManager::getInstance()->getConnection('master'); // which returns a PDO connection object.
```

You may now operate your SQL query with the returned connection as usual:

```php
foreach($dbh->query('SELECT * from FOO') as $row) {
    print_r($row);
}
```

