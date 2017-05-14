### Defining Seed Scripts

To define a basedata seed script:

```php
<?php

namespace AuthorBooks;

use Maghead\Runtime\BaseSeed;

class MySeed extends BaseSeed { 
    public static function seed() {
       Model\Author::create([ 'name' => 'John' ]);
       Model\Book::create([ 'name' => 'Programming PHP' ]);
    }
}
```

Then update your config file by adding the class name of the data
seed class:

```yaml
seeds:
- AuthorBook::MySeed
```

To execute the seed scripts, run the command below:

    php bin/maghead seed
