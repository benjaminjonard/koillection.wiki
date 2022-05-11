Available environment variables:

## Database

| Variable    | Description                                                                   |
|-------------|-------------------------------------------------------------------------------|
| DB_DRIVER   | Your database driver (`pdo_mysql` if using Mysql, `pdo_pgsql` for Postgresql) |
| DB_USER     | Your database user                                                            |
| DB_PASSWORD | Your database password                                                        |
| DB_HOST     | Your database address (ex: 127.0.0.1 or localhost)                            |
| DB_PORT     | Your database port (5432 by default for postgresl, 3306 for mysql)            |
| DB_NAME     | Your database name                                                            |
| DB_VERSION  | Your database server version (ex: 10.3)                                       |

## Misc
| Variable      | Description                                   | Possible values                                     |
|---------------|-----------------------------------------------|-----------------------------------------------------|
| PHP_TZ        | Your timezone                                                         | https://www.w3schools.com/php/php_ref_timezones.asp |
| HTTPS_ENABLED | If your instance uses https (useful for docker installation only)     | `0` or `1`                                          


## Symfony (only change those for debug purpose)

| Variable  | Description                                  | Possible values |
|-----------|----------------------------------------------|-----------------|
| APP_ENV   | Symfony environment, `prod` by default       | `prod` or `dev` |
| APP_DEBUG | Activate Symfony debug mode, `0` by default  | `0` or `1`      |
