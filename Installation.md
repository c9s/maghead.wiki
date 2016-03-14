### Installing LazyRecord through Composer

LazyRecord supports installation through Composer package manager, you may specify the requirement in your `composer.json` config file in your project to install LazyRecord:

```json
{
    "require": {
       "corneltek/lazyrecord": "*"
    }
}
```

If you prefer development branch, you may specify `dev-master` as your required version:

```json
{
    "require": {
       "corneltek/lazyrecord": "dev-master"
    }
}
```

Then, run `composer install` to install LazyRecord:

```sh
$ composer install 
```

After the installation, you shall see an auto-generated script `vendor/autoload.php`, you may run the generated script to make sure it works for you:

```sh
$ php vendor/autoload.php
```


## Installing LazyRecord command-line tool

Simply download the lazyrecord command-line tool:

    $ curl -O https://raw.githubusercontent.com/c9s/LazyRecord/master/bin/lazy
    $ chmod +x lazy

Move it to your PATH path like `/usr/bin`

    $ mv lazy /usr/bin


