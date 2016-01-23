
## Defining single column index

`DeclareSchema` let you be able to define index in the schema class:

```php
class ProductSchema extends DeclareSchema
{
    public function schema()
    {
        $this->column('name')->varchar(32);
        $this->column('identity')->varchar(32);
        $this->index('idx_name', 'name');
    }
}
```

## Defining multiple column index


```php
class ProductSchema extends DeclareSchema
{
    public function schema()
    {
        $this->column('name')->varchar(32);
        $this->column('identity')->varchar(32);
        $this->index('idx_product_query', ['name', 'identity']);
    }
}
```

## Specifying indexing method

Using BTREE:

```php
class ProductSchema extends DeclareSchema
{
    public function schema()
    {
        $this->column('name')->varchar(32);
        $this->column('identity')->varchar(32);
        $this->index('idx_product_query', ['name', 'identity'], 'btree');
    }
}
```

Using HASH:

```php
class ProductSchema extends DeclareSchema
{
    public function schema()
    {
        $this->column('name')->varchar(32);
        $this->column('identity')->varchar(32);
        $this->index('idx_product_query', ['name', 'identity'], 'hash');
    }
}
```


## Retrieving the CreateIndexQuery object

```php
$query = $this->index('idx_product_query'); // Returns SQLBuilder\Universal\Query\CreateIndexQuery
```

## Defining unique index on column object

```php
$this->column('identity')->varchar(32)->unique();
```