See [Configuration section](https://github.com/koillection/koillection/wiki/Configuration) for details on the different configuration options available and their values.

## Using docker-compose (recommended)
#### Step 1 -> Create a `docker-compose.yml` file

```
    version: '3'

    services:
        # Koillection
        koillection:
            image: koillection/koillection
            container_name: koillection
            restart: unless-stopped
            ports:
                - 80:80
            env_file:
                - .env
            depends_on:
                - db
            volumes:
                - ./docker/volumes/koillection/conf:/conf
                - ./docker/volumes/koillection/uploads:/uploads

        # Database : choose one of the following
        db:
            image: postgres:15
            container_name: db
            restart: unless-stopped
            environment:
                - POSTGRES_DB=koillection
                - POSTGRES_USER=root
                - POSTGRES_PASSWORD=root
            volumes:
                - "./volumes/postgresql:/var/lib/postgresql/data"

        #db:
        #    image: mysql:latest
        #    container_name: db       
        #    restart: unless-stopped 
        #    environment:
        #        - MYSQL_ROOT_PASSWORD=root
        #        - MYSQL_DATABASE=koillection
        #        - MYSQL_USER=root
        #    volumes:
        #        - "./docker/volumes/mysql:/var/lib/mysql"
```

####  Step 2 -> Create a `.env` file

```
########################################################################################################
#                                                WEB
#
# APP_DEBUG=1 displays detailed error message
#
# APP_SECRET is a random string used for security, you can use for example openssl rand -base64 21
# APP_SECRET is automatically generated when using Docker
#
# PHP_TZ, see possible values here https://www.w3schools.com/php/php_ref_timezones.asp
########################################################################################################

APP_DEBUG=0
APP_ENV=prod
#APP_SECRET=

HTTPS_ENABLED=1
UPLOAD_MAX_FILESIZE=20M
PHP_MEMORY_LIMIT=512M
PHP_TZ=Europe/Paris


########################################################################################################
#                                                API
#
#
# JWT_PASSPHRASE is a random string used for security, you can use for example openssl rand -base64 21
# JWT_PASSPHRASE is automatically generated when using Docker
########################################################################################################

CORS_ALLOW_ORIGIN='^https?://(localhost|127\.0\.0\.1)(:[0-9]+)?$'
JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
#JWT_PASSPHRASE=

########################################################################################################
#                                                DATABASE
########################################################################################################

DB_NAME=koillection
DB_HOST=db
DB_PORT=5432
DB_USER=root
DB_PASSWORD=root
DB_VERSION=15

```

####  Step 3 -> Review both files and update values if required

####  Step 4 -> Start Koillection
`docker-compose up -d`



## Using git or an archive file
### Requirements

1. PHP

    | Koillection | PHP version | Maintained                |
    |-------------| ----------- | ---------                 |
    | 1.3.x       | 8.1         | :heavy_check_mark:        | 
    | 1.2.x       | 8.0         | :x:                       |
    | 1.1.x       | 7.4         | :x:                       |
    | 1.0.x       | 7.2         | :x:                       |

2. Make sure you have the following PHP extensions installed:
    - `ctype`, `fileinfo`, `gd`, `iconv`, `intl`, `json`, `apcu`
3. A webserver such as Apache2 or nginx 
4. A Postgresql (>= 10) or Mysql (>= 8) database. :warning: MariaDB is not supported, please see issue here [#253](https://github.com/koillection/koillection/issues/253)
5. Node 14 or more and Yarn
6. Composer

### Installation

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
4. In the project root folder execute `composer install --no-dev --classmap-authoritative`
5. Then `php bin/console doctrine:migrations:migrate`
6. Dump translations for interface `php bin/console bazinga:js-translation:dump assets/js --format=js`
7. (Optional) Generate SSH keys for API `php bin/console lexik:jwt:generate-keypair`  (not mandatory if you do not plan on using the API)
8. Configure a vhost (you can find an example for nginx in `docs` folder)
9. Generate assets : `cd assets/ && yarn install && yarn build && cd ..`
10. (Optional) Copy the values contained in `docs/php.ini` in your own `php.ini`. Not mandatory but can improve performance greatly
