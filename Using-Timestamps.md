Defining timestamp columns in schema:

```php
        $this->column('revision_created_at')
            ->timestamp()
            ->null()
            ->isa('DateTime')
            ->default(function() { 
                return new \DateTime;
            });

        $this->column('revision_updated_at')
            ->timestamp()
            ->null()
            ->isa('DateTime')
            ->default(new Raw('CURRENT_TIMESTAMP'))
            ->onUpdate(new Raw('CURRENT_TIMESTAMP'))
            ;
```