To list the indexes created in the database, maghead provides a useful command for you to list the indexes:
(It's currently MySQL only feature), by default, it lists `master` node indexes:

    php bin/maghead index

To list the indexes in the other database:

    php bin/maghead index node3

To list the indexes of some tables:

    php bin/maghead index -t orders -t order_items



