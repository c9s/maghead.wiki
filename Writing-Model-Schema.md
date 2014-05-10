If your database loader runs smoothly, you may now create your own model schema file:

```sh
$ vim src/MyApp/Model/BookSchema.php
```

Put the content below to the file:

```php
<?php
namespace MyApp\Model;
use LazyRecord\Schema;

class BookSchema extends Schema
{
    public function schema()
    {
        $this->column('title')
            ->varchar(80)
            ->label('Book Title')
            ;
        $this->column('author')
            ->varchar(20)
            ->label('Book Author')
            ;
        $this->column('price')
            ->integer()
            ->label('Book Price')
            ->default(299)
            ;
    }
}
```

Then you may run `build-schema` command to compile the schema into static class files:

```sh
$ lazy build-schema
```
```
Found schema classes
Building MyApp\Model\BookSchema
Done
```

To see the generated files, you may run `tree` to see the directory structure:

```sh
$ tree src
```
```
src
└── MyApp
    └── Model
        ├── Book.php
        ├── BookBase.php
        ├── BookCollection.php
        ├── BookCollectionBase.php
        ├── BookSchema.php
        └── BookSchemaProxy.php
```

And your config file structure should be like this:

```
$ tree db
```
```
db
└── config
    ├── database.php
    └── database.yml
```

To convert your schema into SQL and import to your database, you may run:

```
$ lazy sql
```
```
Building Table SQL for MyApp\Model\BookSchema
Building Index SQL for MyApp\Model\BookSchema
Building Foreign Key SQL for MyApp\Model\BookSchema
Setting migration timestamp to 1399712909
Done. 1 schema tables were generated into data source 'default'.
```

If you want to rebuild the tables to your database, you may specify `--rebuild` option to the end of command:

```
$ lazy sql --rebuild
```
```
Building Table SQL for MyApp\Model\BookSchema
Building Index SQL for MyApp\Model\BookSchema
Building Foreign Key SQL for MyApp\Model\BookSchema
Setting migration timestamp to 1399712996
Done. 1 schema tables were generated into data source 'default'.
```