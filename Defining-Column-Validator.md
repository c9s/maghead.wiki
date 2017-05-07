To define a validator for a column in the schema:

```php
        $this->column('address')
            ->varchar(64)
            ->validator(function ($val, $args) {
                if (strlen($val) < 6) {
                    return [false , "The given address is not clear enough"];
                }
                return [true , "Good address"];
            })
```