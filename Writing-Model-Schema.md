If your database loader runs smoothly, you may now create your own model schema file:

```sh
$ vim src/MyApp/Model/BookSchema.php
```

Put the content below to the file:

```php
<?php
namespace MyApp\Model;
use Maghead\DeclareSchema;

class BookSchema extends DeclareSchema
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

Then you may run `schema` command to compile the schema into static class files:

```sh
$ maghead schema
Found schema classes
Checking MyApp\Model\BookSchema...
Done
Comparing...
+ table 'books'              src/MyApp/Model/Book.php
  + title            varchar(80)     isa:str, label:Book Title
  + author           varchar(20)     isa:str, label:Book Author
  + price            integer         isa:int, label:Book Price
  + id               integer         isa:int
```

The `schema` subcommand is actually combined by two commands: "schema build"
and "schema diff", which builds the class files and compares the schemaes with
defined tables in database, It shows you the diff output, so you may know the
difference after you modified the schema files.

If you want to see the diff output only, you may run:

```sh
$ maghead migration diff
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

To load these classes in your application, you need to define autoload rules in your composer.json, for example, I have an application with `MyApp` namespace located in `src/MyApp/` directory:

```json
{
    "require": {
       "maghead/maghead": "*"
    },
    "autoload": {
        "psr-4": {
            "MyApp\\": "src/MyApp/"
        }
    }
}
```

Building Database Tables
----------------------------

Now, we want to convert our model schema into SQL statements.

To convert your schema into SQL and import to your database, you may run:

```
$ maghead sql
```
```
Building Table SQL for MyApp\Model\BookSchema
Building Index SQL for MyApp\Model\BookSchema
Building Foreign Key SQL for MyApp\Model\BookSchema
Setting migration timestamp to 1399712909
Done. 1 schema tables were generated into data source 'default'.
```


Rebuilding Database Tables
-----------------------------

If you want to rebuild the tables to your database, you may specify `--rebuild` option to the end of command:

```
$ maghead sql --rebuild
```
```
Building Table SQL for MyApp\Model\BookSchema
Building Index SQL for MyApp\Model\BookSchema
Building Foreign Key SQL for MyApp\Model\BookSchema
Setting migration timestamp to 1399712996
Done. 1 schema tables were generated into data source 'default'.
```

Cleaning Up Model Schema Files
--------------------------------

If you want to clean up all auto-generated files, you may run:

```
$ maghead schema clean
```

The command above will delete all auto-generated class files, but keep the
schema, model, collection classes.


Adding more columns
----------------------------

Oh if you forgot to write some model columns, you may add them now:

```php
    ...
    $this->column('year')
        ->integer()
        ->label('Year')
        ;

    $this->column('subtitle')
        ->varchar(260)
        ->label('Subtitle')
        ;
    ...
```

Don't worry about it, just run `maghead schema` again, and it will show you the difference:

```
$ maghead schema
```
```
Found schema classes
Checking MyApp\Model\BookSchema...
Done
Comparing...
--- books:data source [default]
+++ books:src/MyApp/Model/Book.php
@@ columns @@
  + year             integer         isa:int, label:Year
  + subtitle         varchar(260)    isa:str, label:Subtitle
```

You don't need to write the alter table syntax by hands, Maghead provides a simple command tool 
to help you migrate the database schema:

```
$ maghead migrate automatic
```
```
Loading schema objects...
QueryOK: ALTER TABLE books ADD COLUMN year integer
QueryOK: ALTER TABLE books ADD COLUMN subtitle varchar(260)
```

The above command compares your database schema and your model schema, the migration manager generates the difference output,
base on the difference, it generates the alter table SQL statements for you.








