LazyRecord's connection manager manages your database connections. To initialise the database connection for your application, you need to setup `LazyRecord\ConfigLoader` to prepare the connection settings.

You may now create a PHP script (which is the entry point of your application):

```sh
$ cat > app.php
```

And paste the content below to the file:

```php
<?php
require 'vendor/autoload.php';
use Maghead\ConfigLoader;
use Maghead\Bootstrap;
$config = ConfigLoader::loadFromFile( __DIR__ . '/db/config/database.yml');
Bootstrap::setup($config, true);  // true -> prepare connection only
```

Remember the auto-generated script file `vendor/autoload.php`? we need that autoloader script to load LazyRecord classes automatically through the spl_autoload_ functions.

And the `init` method initializes the data sources to ConnectionManager, but it won't
create these connections unless you need to operate your model records.

Now, please run this script to make sure it works for you:

```sh
$ php app.php
```

The command above should run silently without any error.

