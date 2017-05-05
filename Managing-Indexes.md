## Defining Indexes

To improve the query performance, you will probably need to define indexes. Maghead currently provides query helpers to help you create cross-platform queries, to define your indexes, please open your schema file, and then add few lines in the schema method:

```php
function schema() {
    ....
    $this->index('idx_book_title', ['title']);
}
```

You can also create compound index:

```php
$this->index('idx_general_order_query', ['org_id', 'store_id']);
```

If you're using Postgresql, then you can use some special features like concurrently:

```php
$this->index('idx_salary', ['last_name', 'salary'])->concurrently();
```

## Listing Indexes

To list the indexes created in the database, maghead provides a useful command for you to list the indexes:
(It's currently MySQL only feature), by default, it lists `master` node indexes:

    php bin/maghead index

To list the indexes in the other database:

    php bin/maghead index node3

To list the indexes of some tables:

    php bin/maghead index -t orders -t order_items



