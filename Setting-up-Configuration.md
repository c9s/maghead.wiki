### LazyRecord Configuration

First, you need to create a config file in YAML format, and paste the config content to `db/config/database.yml`:

```sh
$ mkdir -p db/config/database.yml
$ cat > db/config/database.yml
```

And the content below is your config:

```yaml
---
bootstrap:
  - vendor/autoload.php
schema:
  auto_id: 1
  paths:
    - src/App/Model
data_sources:
  default:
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

LazyRecord command-line tool is named `lazy`, which reads your configuration through a symlink `.lazy.php`. The symlink points to your database configuration file.

You may run `lazy build-conf` to build your configuration and create the config symlink:

```sh
$ lazy build-conf db/config/database.yml
```
```
Building config from db/config/database.yml
Making link => .lazy.yml
Done.
```

### Creating Database

If you want to use PostgreSQL or MySQL as your backend database, you can create your database through the 
`create-db` command provided by `lazy`:

```sh
$ lazy create-db
creating database myapp...
Done
```
