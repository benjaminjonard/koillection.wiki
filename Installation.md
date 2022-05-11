# Installation

## Using git or an archive file

1. `git clone` the repository or download and unzip the project archive
2. Create a `.env.local` file and copy the content of `.env` in it
3. In `.env.local` replace the values by your configuration and remove all curly braces
    - `APP_ENV` -> Symfony environment, prod by default
    - `APP_DEBUG` -> activate Symfony debug mode, 0 or 1
    - `DB_DRIVER` -> pdo_mysql or pdo_pgsql
    - `DB_USER` -> your database user
    - `DB_PASSWORD` -> your database password
    - `DB_HOST` -> your database address (ex: 127.0.0.1 or localhost)
    - `DB_PORT` -> your database port (5432 by default for postgres, 3306 for mysql)
    - `DB_NAME` -> your database name
    - `DB_VERSION` -> your postgres server version (ex: 10.3)    
    - `PHP_TZ` -> Your timezone (ex: Europe/Paris)
4. In the project root folder execute `bin/composer install --classmap-authoritative`
5. Then `php bin/console doctrine:migrations:migrate`
6. (Optional) Generate SSH keys for API `php bin/console lexik:jwt:generate-keypair`  (not mandatory if you do not plan on using the API)
7. Configure a vhost (you can find an example for nginx in `docs` folder)
8. Generate assets : `cd assets/ && yarn install && yarn build && cd ..`
9. (Optional) Copy the values contained in `docs/php.ini` in your own `php.ini`. Not mandatory but can improve performance greatly

## Using Docker
* https://github.com/koillection/koillection-docker ->  Comes with PHP FPM and nginx, based on the last release of Koillection.