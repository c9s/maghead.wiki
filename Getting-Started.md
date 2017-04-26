### Installation 

Maghead ORM supports installation through Composer package manager, to install:

```sh
$ composer require maghead/maghead "4.0.x-dev"
```

After the installation, you shall see an auto-generated script `vendor/autoload.php`, you may run the generated script to make sure it works for you:

```sh
$ php vendor/autoload.php
```

And then, make sure it works:

```
php vendor/bin/maghead 
```

### Configuration

First, you need to create a config file in YAML format, and paste the config content to `db/config/database.yml`:

```sh
$ mkdir -p db/config/database.yml
$ cat > db/config/database.yml
```

And the content below is your config:

```yaml
---
cli:
  bootstrap: vendor/autoload.php
schema:
  auto_id: 1
  paths:
    - src/App/Model
instance:
  local:
    driver: mysql
    host: localhost
    user: root
    pass: qwer1234
databases:
  master:
    driver: mysql
    database: myapp
    host: localhost
    user: root
    pass: qwer1234
```

Please note the `vendor/autoload.php` is your application bootstrap script, if you don't have one, you may change the bootstrap script path to generated autoloader script `vendor/autoload.php`.

The `schema.paths` denotes the paths where you define your model schema files.

The `auto_id` denotes the auto-defined primary key (id), so you don't need to define the id primary key in every schema files.


### Connecting Configuration With The Command-line tool

Maghead ORM command-line tool is named `maghead`, which reads your configuration through a symlink `.lazy.php`. The symlink points to your database configuration file.

You may run `maghead use` command to build your configuration and create the config symlink:

```sh
$ vendor/bin/maghead use db/config/database.yml
```
```
Building config from db/config/database.yml
Making link => .lazy.yml
Done.
```


