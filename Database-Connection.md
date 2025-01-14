# Update env to connect your database
```php

DB_CONNECTION=mysql
DB_HOST=`dbhost`
DB_PORT=`dbport`
DB_DATABASE=`dbname`
DB_USERNAME= `dbusername`
DB_PASSWORD= `dbpassword` 
```

# Update localhost/config/database.php
```php
        'mysql' => [
            'driver' => 'mysql',
            'url' => env('DB_URL'),
            'host' => env('DB_HOST', 'dbhost'),
            'port' => env('DB_PORT', 'dbport'),
            'database' => env('DB_DATABASE', 'dbname'),
            'username' => env('DB_USERNAME', 'dbusername'),
            'password' => env('DB_PASSWORD', 'dbpassword'),
            'unix_socket' => env('DB_SOCKET', ''),
            'charset' => env('DB_CHARSET', 'utf8mb4'),
            'collation' => env('DB_COLLATION', 'utf8mb4_unicode_ci'),
            'prefix' => '',
            'prefix_indexes' => true,
            'strict' => true,
            'engine' => null,
            'options' => extension_loaded('pdo_mysql') ? array_filter([
                PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
            ]) : [],
        ],
```

