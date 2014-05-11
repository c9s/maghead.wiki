```php
use LazyRecord\ConnectionManager;

$conn = ConnectionManager::getInstance()->getConnection('default'); // which returns a PDO connection object.
```